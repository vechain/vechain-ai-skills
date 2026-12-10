# Governance (VeVote & VeBetterDAO)

## When to use

Use when the user asks about: voting, proposals, steering committee elections, VOT3 governance, on-chain voting mechanisms.

## Two Governance Systems

| System | Platform | Voting Asset | Purpose |
|--------|----------|-------------|---------|
| **VeVote** | [vevote.vechain.org](https://vevote.vechain.org/) | Stargate NFTs | Protocol upgrades, steering committee elections, network parameters |
| **VeBetterDAO Governor** | VeBetterDAO dApp | VOT3 token | dApp allocation rounds, ecosystem fund distribution, DAO proposals |

---

## VeVote (Protocol Governance)

On-chain governance platform where Validators and Node holders vote on proposals. All votes are recorded on-chain (tamper-proof, publicly verifiable).

### Proposal Types

- **Steering Committee Voting** -- Election of the Board of Steering Committee
- **All Stakeholders Voting** -- Protocol changes (e.g., VIP-253 Hayabusa upgrade)

### Voting Power

Weighted by **Stargate NFT tier level** (highest to lowest):

Mjolnir X → Thunder X → Strength X → VeThor X → Mjolnir → Thunder → Strength → Flash → Lightning → Dawn

Voting units in the contract are scaled by 100 to avoid underflow (e.g., 150 = 1.5x).

### Voting Rules

- Total voting power applied to the option you select
- One vote per wallet per proposal, **cannot be changed**
- Options: **For**, **Against**, **Abstain**
- Power calculated at the moment of vote (not at proposal start)

### Delegation

Via Stargate NFT **Node Manager** feature: an NFT owner assigns a secondary wallet that gains full voting power for managed NFT(s).

### Contract Address

| Contract | Network | Address |
|----------|---------|---------|
| Steering Committee Vote | Mainnet | `0xDBAeC4165A6cff07901C41D3561EEFdCFbc20CB6` |

### Developer Resources

- **Monorepo**: [github.com/vechain/vevote](https://github.com/vechain/vevote) -- `packages/contracts/` + `apps/frontend/`
- **Legacy contracts**: [github.com/vechain/vevote-contracts](https://github.com/vechain/vevote-contracts)
- **Stack**: Solidity + Hardhat (contracts), React + Vite (frontend), VeChain Kit (wallet)

---

## VeBetterDAO Governance

Uses OpenZeppelin **Governor pattern** (AccessControl + UUPSUpgradeable).

### Voting Token: VOT3

- Obtained by swapping B3TR at **1:1 ratio** (auto-delegates to holder on receipt)
- Minimum **1 VOT3** to participate in governance
- See [vebetterdao.md](vebetterdao.md) for B3TR/VOT3 token details and contract addresses

### Proposal Requirements

- Must hold a **GM Moon NFT** (level 2+)
- Must create a **Discourse thread** at least 3 days before submitting

### Proposal Types

- **Actionable**: triggers on-chain action (treasury transfer, contract call)
- **Non-Actionable**: expresses direction/idea without immediate on-chain execution

### Governance Proposals

1. Proposer creates proposal with VOT3 deposit (V11 `propose` takes 7 args incl. `maxBudget` for the optional B3TR implementation cost; pass `0` to skip the community-execution flow)
2. **Deposit threshold**: 2% of total B3TR supply must be deposited in VOT3 → temperature check (capped at 5M VOT3)
3. If threshold reached before waiting period ends → proposal becomes active
4. Voting period opens; quorum: **30% of total VOT3 supply** (FOR + AGAINST + ABSTAIN all count)
5. If quorum met and "yes" > "no" → queued to TimeLock → executed after delay
6. After Executed (or Succeeded for non-actionable) → V11 Community Execution flow takes over (see section below)

**Deposits count as allocation voting power**: locked VOT3 deposits are included in the XAllocation snapshot and grant voting power in allocation rounds even while locked.

### Community Execution Framework (V11)

Standard proposals with `maxBudget > 0` carry an on-chain B3TR implementation cost that is paid out after delivery. Grants are NOT in this flow — they use milestone payouts via `proposeGrant`.

**Lifecycle (V11 states)**:

```
Pending → Active → Succeeded → Queued → Executed → InDevelopment → Completed → (Paid)
                  ↘ Defeated / DepositNotMet / Canceled
```

**Key entrypoints on `B3TRGovernor` v11**:

| Function | Caller | Purpose |
|---|---|---|
| `propose(targets, values, calldatas, description, startRoundId, depositAmount, maxBudget)` | Anyone meeting standard requirements | Lock the implementation cost at creation. `maxBudget = 0` disables the community-execution flow. |
| `markAsInDevelopment(proposalId, payee, description, implementationDiscussion, contributors[])` | Proposer **or** `PROPOSAL_STATE_MANAGER_ROLE` | One-shot. Registers the single payout address + metadata. Requires `Executed` (or `Succeeded` if non-executable). When `maxBudget > 0`, `payee` must be non-zero; when `maxBudget == 0`, `payee` must be zero. |
| `updateCommunityExecution(proposalId, payee, description, implementationDiscussion, contributors[])` | Proposer **or** `PROPOSAL_STATE_MANAGER_ROLE` | Replace any field while proposal is `InDevelopment` or `Completed` AND `claimPayout` not yet called. |
| `markAsCompleted(proposalId)` | `PROPOSAL_STATE_MANAGER_ROLE` only | Flip dev state to `Completed` once delivery is verified. |
| `claimPayout(proposalId)` | **Anyone** (idempotent) | Pulls the full `maxBudget` from Treasury to the registered payee in a single B3TR transfer. Requires `Completed`. |
| `resetDevelopmentState(proposalId)` | `PROPOSAL_STATE_MANAGER_ROLE` only | Admin escape hatch. |

**Funds flow**: `maxBudget` is a commitment, not an escrow. B3TR stays in Treasury until `claimPayout`, which calls `Treasury.transferB3TR(payee, maxBudget)`. The Governor must hold `Treasury.GOVERNANCE_ROLE` (granted as part of the V11 upgrade).

**Contributors**: `contributors[]` is an on-chain string array (GitHub/X handles or URLs) for attribution only, capped at `maxContributorsPerProposal` (currently 20). The single `payee` receives the full budget — distribution to contributors happens off-chain.

**Events**: `ProposalBudgetSet`, `ProposalInDevelopment`, `ProposalInDevelopmentDetails`, `ProposalContributorsSet`, `ProposalCompleted`, `ProposalPayoutClaimed`, `ProposalDevelopmentStateReset`.

**Key errors**: `InvalidPayeeAddress`, `MissingProposalBudget`, `TooManyContributors`, `PayeesAlreadyFinalized`, `PayoutAlreadyClaimed`, `NotReadyToClaim`, `UnauthorizedCommunityExecution`.

### Allocation Rounds

- Weekly rounds where VOT3 holders vote on X2Earn app funding
- **100% vote-based** allocation (no base allocation; base allocation % = 0 since Jan 2025)
- **Allocation cap**: 20% per app (ensures at least 6 apps participate)
- **Quadratic Funding** formula: allocation proportional to `(sum of sqrt(votes))^2`, emphasizing number of distinct supporters over vote size. Admins can disable QF (switches to linear; takes effect next round)
- Quorum: **1% of total VOT3 supply**. If not met, distribution still occurs using last valid round's vote percentages. New apps in a failed round only receive base allocation (currently 0%)
- **Snapshot**: VOT3 holdings and completed actions are snapshotted at round start; changes after that don't count
- **Voting**: one vote per user per round; can split across multiple apps (e.g., 30 VOT3 to app A, 70 to app B)
- **Distribution trigger**: `claim()` is public — anyone can call it. VeBetterDAO team runs a scheduler to trigger at each new round
- Unallocated/unclaimed funds go to Treasury

### Vote Delegation

- Auto-delegation enabled: converting B3TR → VOT3 or receiving VOT3 auto-delegates to your address
- **Important for smart contracts**: auto-delegation does NOT work for contracts; if a contract receives VOT3 and wants to participate in governance, it must call `delegate()` manually (one-time)

### Voter Rewards

- **Vote2Earn Pool**: Rewards all participants proportionally to VOT3 balance (linear since round 23; quadratic rewarding disabled)
- **GM Rewards Pool**: 5% of weekly emissions → voters with GM NFT (Moon level 2+), weighted by GM NFT reward weight
- Participation in **both governance proposals and XAllocation votes** counts for rewards

### GM NFT Levels

Free node-based GM upgrades have been removed by governance (all node tiers map to Level 1 / Earth; attached nodes can be detached anytime without affecting paid B3TR progress). Levels 2–8 are active via B3TR donations with an 8% progressive per-tier ROI bonus, while Levels 9–10 are temporarily soft-locked (`1,000,000,000 B3TR`) pending a future supply-cap proposal:

| Level | Name | Step B3TR to Upgrade | Cumulative B3TR | Reward Weight |
|-------|------|----------------------|-----------------|---------------|
| 1 | Earth | Free (requires governance participation) | 0 | -- |
| 2 | Moon | 5,000 | 5,000 | 1 |
| 3 | Mercury | 12,500 | 17,500 | 3.7 |
| 4 | Venus | 25,000 | 42,500 | 9.53 |
| 5 | Mars | 50,000 | 92,500 | 22.13 |
| 6 | Jupiter | 80,000 | 172,500 | 43.9 |
| 7 | Saturn | 130,000 | 302,500 | 82.1 |
| 8 | Uranus | 210,000 | 512,500 | 148.75 |
| 9 | Neptune | Soft-locked (1,000,000,000) | -- | -- |
| 10 | Galaxy | Soft-locked (1,000,000,000) | -- | -- |

### Upgradeable Governance Parameters

- **Voting Period**: must equal or be shorter than Emissions cycle
- **Quorum**: 30% of total VOT3 supply
- **Deposit Threshold**: 2% of total B3TR supply (in VOT3), capped at 5M VOT3
- **Voting Threshold**: minimum 1 VOT3 to vote
- **Minimum Voting Delay**: 3 days (PENDING → active)
- **Timelock Minimum Delay**: wait time before execution after queuing
- **Function Restrictions**: can enable/disable whitelist of callable contract functions
- **Allocation Cap**: 20% max per app
- **Base Allocation %**: 0% (currently all vote-based)
- **`maxContributorsPerProposal`** (V11): cap on V11 contributors array — currently 20, set at V11 upgrade, no runtime setter (changing requires a Governor upgrade)

---

## VePassport (Voting Eligibility)

Verifies wallet authenticity for VeBetterDAO allocation round voting. Requires **4 sustainable actions in the last 4 rounds**.

| Contract | Network | Address |
|----------|---------|---------|
| VePassport | Mainnet | `0x35a267671d8EDD607B2056A9a13E7ba7CF53c8b3` |
