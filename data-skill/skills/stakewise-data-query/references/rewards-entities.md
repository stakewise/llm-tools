# Rewards entities

Reward splitters that share fee proceeds between beneficiaries. Use for "who gets paid from this vault's fee?", "what's my reward-splitter share?".

### RewardSplitter

**Description.** A contract that splits a vault's fee proceeds between named beneficiaries. The vault's `feeRecipient` points at the splitter; the splitter then distributes by share weight. One RewardSplitter per splitter contract.

**Query example.**

```graphql
{
  rewardSplitters(where: { vault: "0xVAULT" }) {
    id
    owner
    claimer
    totalShares
    version
    vault {
      id
      displayName
    }
    shareHolders {
      address
      shares
      earnedVaultShares
      earnedVaultAssets
    }
  }
}
```

**Arguments.**

- `where.vault` — find the splitter for a specific vault.
- `where.owner` — splitters administered by a given address.

**Modification.** Adding/removing beneficiaries or changing the share split is an owner-only transaction on the splitter contract — defer to the SDK.

**Response fields.**

- `id: ID!` — splitter contract address (lowercase).
- `version: BigInt!` — splitter contract version.
- `owner: Bytes!` — admin who can change beneficiaries.
- `claimer: Bytes` — optional auto-claimer permission (nullable).
- `totalShares: BigInt!` — sum of beneficiary shares (in practice `100e18`).
- `vault: Vault!`
- `shareHolders: [RewardSplitterShareHolder!]!` — derived list of beneficiaries.

### RewardSplitterShareHolder

**Description.** One beneficiary entry on a reward splitter. Use to answer "what's my share of this vault's fee?" or "what have I earned via this splitter so far?".

**Query example.**

```graphql
{
  rewardSplitterShareHolders(where: { address: "0xBENEFICIARY" }) {
    id
    address
    shares
    earnedVaultShares
    earnedVaultAssets
    rewardSplitter {
      id
      totalShares
      vault {
        id
        displayName
      }
    }
  }
}
```

**Arguments.**

- `where.address` — beneficiary wallet address. Find all splitter positions a user has.
- `where.rewardSplitter` — beneficiaries on a specific splitter.
- `where.vault` — beneficiaries via splitters on a specific vault.

**Response fields.**

- `id: ID!` — composite `<splitterAddress>-<holderAddress>`.
- `rewardSplitter: RewardSplitter!`
- `vault: Vault!`
- `address: Bytes!` — beneficiary wallet address (lowercase).
- `shares: BigInt!` — beneficiary share count (out of `RewardSplitter.totalShares`).
- `earnedVaultShares: BigInt!` — accumulated vault shares earned via this allocation (wei).
- `earnedVaultAssets: BigInt!` — same in asset-denominated wei.
