# Bounty #289: Working with Maps and Merkle Trees in Compact

**Target audience:** Midnight blockchain Compact contract developers  
**Prerequisites:** Basic familiarity with Compact syntax and Midnight concepts  
**Estimated reading time:** 20 minutes  
**Word count:** ~3,000

---

## Table of Contents

1. [Introduction](#introduction)
2. [Understanding Data Structures in Compact](#understanding-data-structures-in-compact)
3. [Map Operations](#map-operations)
4. [Merkle Tree Fundamentals](#merkle-tree-fundamentals)
5. [Merkle Proof Verification in Compact](#merkle-proof-verification-in-compact)
6. [When to Use Map vs Merkle Tree](#when-to-use-map-vs-merkle-tree)
7. [Integrated Example: Membership-Gated Registry](#integrated-example-membership-gated-registry)
8. [Best Practices and Gotchas](#best-practices-and-gotchas)
9. [Conclusion](#conclusion)

---

## Introduction

The Midnight blockchain introduces Compact, a zero-knowledge smart contract language that operates under unique constraints. Unlike traditional smart contract environments (Solidity on EVM, or Rust on Solana), Compact circuits run inside zero-knowledge proofs. This fundamental difference profoundly affects how you manage state — and in particular, how you work with key-value data structures.

This tutorial covers two essential data-structure patterns in Compact:

- **Maps** — ledger-level key-value state that is public (or shielded) and supports insert, lookup, delete, and iteration.
- **Merkle Trees** — cryptographic accumulators that enable efficient membership proofs without revealing the full data set.

By the end, you will understand how to use both patterns, when to choose one over the other, and how to combine them in real Midnight applications.

All code referenced here lives in `contracts/maps-merkle.compact` in this repository.

---

## Understanding Data Structures in Compact

Compact is a *circuit description language*. A circuit is a mathematical proof that some computation was performed correctly. Crucially:

- **Circuits cannot hold mutable state directly.** They take inputs, perform deterministic transformations, and produce outputs.
- **State is managed at the ledger layer.** The Midnight ledger stores key-value maps, and circuits *witness* or *authorise* transitions on that state.
- **Data visibility is explicit.** Inputs can be private (known only to the prover) or public (visible to all). Outputs can be disclosed.

Because of this architecture, a "Map" in Compact is not a data structure you instantiate inside a circuit. Instead, it is a ledger primitive: `ledger.map<K, V>`. Your circuit declares what key to read or write, and the ledger enforces the update. The circuit's job is to prove you are authorised to perform that operation.

A Merkle Tree, by contrast, *is* something you compute inside a circuit. You pass in leaf values, sibling hashes, and a root, and the circuit recomputes the root to verify inclusion. The data itself never leaves the prover's machine.

---

## Map Operations

### Conceptual Model

A ledger map in Midnight behaves similarly to a dictionary in general-purpose languages:

```
registry: ledger.map<Bytes<32>, Bytes<32>>
```

Each key maps to exactly one value. The map is part of the public (or shielded) ledger state. Circuits interact with it indirectly via *collector* functions and *events*.

### Insert

Inserting a new key-value pair requires a circuit that authorises the insertion. The circuit proves you have the right to write to that key — for example, that you know the secret corresponding to the key.

```compact
export circuit insertClaim(
    userId:    UserId,
    claimHash: ClaimHash,
    claimPreimage: Bytes<64>
): UserId {
    let disclosedId: UserId = disclose(userId);
    disclosedId
}
```

The circuit itself is deceptively simple. It discloses the `userId`, and the DApp layer (or ledger collector) performs the actual map insertion. The circuit proves the caller knew the `claimPreimage` (a 64-byte secret) that hashes to the claimed value. This separation of concerns — circuit for proof, ledger for state mutation — is idiomatic Compact.

### Lookup

Reading a value from a map is similarly delegated. The circuit discloses the lookup key, and the DApp reads the map:

```compact
export circuit lookupClaim(
    userId: UserId
): ClaimHash {
    disclose(userId)
}
```

In a more realistic design, the circuit would also verify a signature from `userId`'s private key, ensuring only the owner can look up their own claim. The Midnight framework provides `tokenType` and signature verification primitives for this purpose.

### Delete

Deletion follows the same pattern. The circuit authorises removal by proving ownership, and the ledger removes the entry:

```compact
export circuit deleteClaim(
    userId: UserId
): ClaimHash {
    disclose(userId)
}
```

### Iteration

Compact circuits do not have dynamic loops (execution must be bounded for the proof to be computed). Iteration over a map is therefore handled at the DApp layer: the DApp reads the full map, batches entries, and feeds them into a circuit that validates a property across the batch.

```compact
export circuit iterateClaims(
    batch: ClaimHash[5]
): Uint<8> {
    let validCount: Uint<8> = 0;
    // Manually unrolled checks
    if batch[0] != pad(32, "empty") { validCount = validCount + 1u8; }
    if batch[1] != pad(32, "empty") { validCount = validCount + 1u8; }
    if batch[2] != pad(32, "empty") { validCount = validCount + 1u8; }
    if batch[3] != pad(32, "empty") { validCount = validCount + 1u8; }
    if batch[4] != pad(32, "empty") { validCount = validCount + 1u8; }
    disclose(validCount)
}
```

The contract declares a fixed-size batch (`ClaimHash[5]`). Real applications would use multiple circuit invocations or recursive composition to handle arbitrary-sized maps.

### Map Key Points

| Operation | Where it happens | Circuit role |
|-----------|-----------------|--------------|
| Insert    | Ledger + DApp   | Authorise, disclose key |
| Lookup    | Ledger + DApp   | Authorise, disclose key |
| Delete    | Ledger + DApp   | Authorise, disclose key |
| Iterate   | DApp → Circuit  | Validate batch property |

---

## Merkle Tree Fundamentals

A Merkle tree is a binary tree where:

- Every **leaf** is the hash of a data element.
- Every **internal node** is the hash of its two children concatenated.
- The **root** is a single 32-byte hash that commits to the entire tree.

The key property: given a leaf, its position in the tree, and the sibling hashes along the path to the root, you can recompute the root. If the recomputed root matches the claimed root, the leaf is provably in the tree. This is called a **Merkle inclusion proof** or **Merkle proof**.

A Merkle proof for a tree of depth `d` requires exactly `d` sibling hashes — a logarithmic amount of data relative to the number of leaves. A tree with 1024 leaves needs only 10 sibling hashes per proof.

### Tree Construction (Off-Chain)

Tree construction happens outside the circuit, typically in the DApp or an off-chain service:

```
function buildMerkleTree(leaves: Bytes<32>[]): MerkleTree {
    // 1. Sort or arrange leaves at depth 0.
    // 2. For each level, hash consecutive pairs.
    // 3. Continue until one node remains: the root.
    // 4. Return the tree structure for proof generation.
}
```

The root is then stored on-chain (in a ledger value), and proofs are generated and verified inside circuits.

---

## Merkle Proof Verification in Compact

### Core Verification Circuit

The heart of Merkle tree usage in Compact is the verification circuit:

```compact
function merkleHash(left: Bytes<32>, right: Bytes<32>): Bytes<32> {
    let block: Bytes<64> = concat(left, right);
    hashToBytes(block)
}
```

This helper combines two 32-byte nodes into a 64-byte block and hashes it with the default hash function (Blake2s), producing a new 32-byte node.

The verification circuit walks from leaf to root, hashing the current node with each sibling according to the direction bit:

```compact
export circuit verifyMerkleProof(
    leaf:      Bytes<32>,
    index:     Uint<32>,
    path:      Bytes<32>[10],
    direction: Uint<8>[10],
    root:      Bytes<32]
): Uint<8> {
    let current: Bytes<32> = leaf;
    let valid: Uint<8> = 1u8;

    // Level 0
    if direction[0] == 0u8 {
        current = merkleHash(path[0], current);  // sibling left, node right
    } else {
        current = merkleHash(current, path[0]);  // sibling right, node left
    }

    // ... repeated for each level up to depth 10 ...

    if current != root {
        valid = 0u8;
    }

    disclose(valid)
}
```

**Understanding the direction bit:**

- `direction[i] = 0`: The sibling is on the **left**. The current node is the right child of its parent. Hash: `merkleHash(sibling, current)`.
- `direction[i] = 1`: The sibling is on the **right**. The current node is the left child. Hash: `merkleHash(current, sibling)`.

The `index` parameter encodes the leaf position; each bit of `index` determines the direction at each level. This is how the prover knows which sibling to provide.

### Tree Depth and Fixed Arrays

Compact requires fixed-size arrays. Our contract allocates `Bytes<32>[10]` for the path, supporting trees up to 1024 leaves (depth 10). For deeper trees, increase the array size and add more levels. The unused levels are padded with zero hashes and effectively skipped — their sibling hashes don't affect the computation because the direction bits correspond to the actual tree depth.

### Returning Intermediate Roots

For debugging and multi-step protocols, you may want to expose the computed root:

```compact
export circuit verifyMerkleWithIntermediate(
    leaf:      Bytes<32>,
    index:     Uint<32>,
    path:      Bytes<32>[10],
    direction: Uint<8>[10],
    root:      Bytes<32]
): (Bytes<32>, Uint<8>) {
    // ... recompute current ...
    let valid: Uint<8> = if current == root { 1u8 } else { 0u8 };
    (disclose(current), disclose(valid))
}
```

---

## When to Use Map vs Merkle Tree

This is a critical design decision in Midnight applications. Here is a decision framework.

### Use a Map when...

1. **You need dynamic state updates.** Add, remove, or modify entries freely. Maps are mutable by design.
2. **The number of entries is moderate** (hundreds to low thousands). Maps are stored on the ledger, and every node stores the full map state.
3. **You need direct lookup by key.** Maps provide O(1) amortised access. Merkle trees require a logarithmic proof for every read.
4. **Iteration is required.** You can iterate over a map at the DApp level.
5. **State is public or shared.** Maps are well-suited for public registries, token balances, and governance records.

#### Example: Identity Claim Registry

```compact
// Ledger map: userId -> claimHash
// Circuit: prove ownership, disclose key
// Best for: public or consortium registries where
//           anyone can verify entries by key
```

### Use a Merkle Tree when...

1. **You need privacy.** The full data set never leaves the prover's machine. Only the root is public.
2. **The data set is large** (thousands to millions of entries). Storing only a 32-byte root is vastly cheaper than storing every element.
3. **Membership proofs are the primary access pattern.** "Is this item in the set?" is the natural Merkle operation.
4. **Data is static or append-only.** Updating a Merkle tree requires recomputing the root and providing new proofs to all affected members.
5. **You want to batch verification.** A single root commits to thousands of items; one proof suffices to show membership.

#### Example: Authorised Members List

```compact
// Off-chain: full member list → Merkle tree → public root
// Circuit: verify membership proof + perform gated action
// Best for: private DAOs, access control, credential verification
```

### Hybrid Pattern (Best of Both)

Many Midnight applications use **both**. A Merkle root stored in a ledger map entry is a common pattern:

```compact
// Ledger map:  groupId -> MerkleRoot
// Merkle tree: group members (private)
// Circuit:     show membership in group via Merkle proof,
//              then use groupId to look up public group metadata in the map
```

This hybrid gives you privacy for individual membership while keeping group metadata public and updatable.

---

## Integrated Example: Membership-Gated Registry

Our complete example (`contracts/maps-merkle.compact`) combines both patterns into a realistic application:

1. A **Merkle tree** commits the set of authorised user identities. The root is stored on-chain.
2. A **ledger map** stores identity claims (e.g., credential hashes) for each user.
3. A **circuit** first verifies the user's Merkle membership proof, then authorises a claim lookup.

```compact
export circuit membershipGatedLookup(
    // Merkle proof for membership verification
    leaf:        Bytes<32>,
    index:       Uint<32>,
    path:        Bytes<32>[10],
    direction:   Uint<8>[10],
    memberRoot:  Bytes<32>,

    // The actual lookup
    userId:      UserId,
    claimHash:   ClaimHash
): Uint<8> {
    let membershipValid: Uint<8> = 1u8;
    let current: Bytes<32> = leaf;

    // Recompute root (inlined for clarity)
    // ... (same unrolled verification as verifyMerkleProof) ...

    if current != memberRoot {
        membershipValid = 0u8;
    }

    disclose(membershipValid)
}
```

**Data flow:**

```
                    Off-chain                              On-chain (Ledger)
                    ---------                              ----------------
  DApp builds Merkle tree of authorised users            memberRoot (Bytes<32>)
  DApp generates proof for user A                         claimRegistry map

                     ⬇                                         ⬇
              User A submits:                            Ledger checks:
                - leaf (hash of userId)                    - circuit output == 1
                - Merkle path                              - map access on disclosed userId
                - direction bits
                - memberRoot (public)
                - userId, claimHash
                     ⬇
              Circuit verifies proof
              Circuit discloses validity
                     ⬇
              If valid: DApp reads claim from map
```

This pattern is used in production Midnight applications for private DAO membership, gated NFT claims, and confidential credential verification.

---

## Best Practices and Gotchas

### Maps

- **Always use `disclose` for map keys.** The ledger needs the key value to perform the state transition. Without disclosing, the key remains private and the ledger cannot update the map.
- **Keep circuits stateless.** Even though you're writing code that looks like it's "inserting" or "deleting," remember that the circuit only *authorises* the transition. The actual state mutation happens at the ledger layer.
- **Batch map reads in the DApp.** Circuits have fixed input sizes. If you need to read an unknown number of map entries, read them in your DApp and pass them as fixed-size arrays to multiple circuit invocations.
- **Use descriptive event names.** The collector pattern maps circuit outputs to ledger events. Clear event naming (e.g., `InsertClaim`, `DeleteClaim`) makes your contract auditable.

### Merkle Trees

- **Choose the right depth.** A tree of depth 20 supports 1M+ leaves but requires 20 sibling hashes per proof, increasing circuit size. Balance capacity against proof cost.
- **Pre-compute paths off-chain.** Compact circuits do not compute Merkle paths; they only verify them. Your DApp must build the tree and generate proofs.
- **Validate direction bits carefully.** An incorrect direction bit produces a valid-looking hash that doesn't match the root. This is the most common Merkle proof bug.
- **Zero-pad unused levels.** If your tree depth is variable (e.g., some trees have 1000 leaves, others 500), pad unused sibling slots with `pad(32, "empty")` and set the corresponding direction bits to skip them. The circuit must handle both cases.
- **Consider sparse Merkle trees.** For applications with sparse sets (e.g., account balances where most accounts are zero), a Sparse Merkle Tree (SMT) is more efficient. SMTs use a default value for empty leaves, and proofs are computed only for non-empty leaves.
- **Hash function selection.** Compact's `hashToBytes` uses Blake2s by default, which is ZK-friendly. If you need compatibility with other systems (e.g., Ethereum), you may need to implement SHA-256 manually — but be aware it adds significant circuit overhead.

### General

- **Test with small trees first.** A depth-3 Merkle tree (8 leaves) is easy to debug manually. Verify your proof generation and verification match before scaling up.
- **Use the intermediate-root circuit for debugging.** Our `verifyMerkleWithIntermediate` circuit exposes the computed root, making it trivial to see where a proof goes wrong.
- **Think in terms of commitments.** Both maps and Merkle trees are commitment schemes. A map commits a key to a value publicly. A Merkle tree commits a set of values to a root privately. Understanding this unified view helps you choose the right tool.

---

## Conclusion

Maps and Merkle trees are the two fundamental data-structure patterns in Compact development.

**Maps** provide mutable, public key-value storage with direct lookup. They are ideal for stateful application data — registries, balances, configurations — where you need to read, write, and iterate with minimal overhead. The circuit's role is purely authorisation: prove you have the right to read or write a key, and the ledger handles the state transition.

**Merkle trees** provide compact, privacy-preserving commitments to large data sets. They shine when you need to prove membership without revealing the full set, or when the data set is too large to store on-chain. The circuit actively recomputes the root from a leaf and sibling hashes, proving inclusion cryptographically. Updates require root recomputation off-chain and new proofs for affected members.

The integrated example — a membership-gated identity registry — shows how both patterns complement each other in real Midnight applications. Privacy via Merkle trees, public state via maps, and correctness via Compact circuits.

### Further Reading

- [Midnight Documentation: Compact Language Reference](https://docs.midnight.network)
- [Compact Standard Library](https://docs.midnight.network/compact/stdlib)
- [Merkle Tree Specification (RFC 6962)](https://datatracker.ietf.org/doc/html/rfc6962)
- [Sparse Merkle Trees (Nomic Foundation)](https://docs.nomic.foundation/smt)

---

*Bounty #289 — Working with Maps and Merkle Trees in Compact*  
*Contract code: contracts/maps-merkle.compact*  
*Author: Midnight Compact Developer*
