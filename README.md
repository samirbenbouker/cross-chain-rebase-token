# 🔁 Cross-Chain Rebase Token — Architecture & Code Overview

This repository implements a **cross-chain rebase (interest-accruing) ERC20 token** backed by ETH deposits and designed to be **bridgeable across chains** while preserving each user’s individual interest rate.

The system is composed of three core contracts in `src/`, supported by deployment scripts (`script/`) and a comprehensive test suite (`test/`).

---

## 📁 `src/` — Core Smart Contracts

The `src/` folder contains **all production-grade protocol logic**.
It defines how interest accrues, how ETH is deposited and redeemed, and how tokens are bridged cross-chain.

### Contracts in `src/`

* `RebaseToken.sol` — ERC20 rebase token with per-user interest rates
* `RebaseTokenPool.sol` — Cross-chain token pool (CCIP-style)
* `Vault.sol` — ETH deposit & redemption gateway

---

## 🪙 `RebaseToken.sol` — Interest-Bearing ERC20

### 🎯 Purpose

`RebaseToken` is an **ERC20-compatible token** whose balances **increase over time** via a **linear interest model**.
Each user accrues interest at the **interest rate that was active when they last deposited, received, or bridged tokens**.

Key properties:

* Interest accrues lazily (minted only on interaction)
* Interest rates can **only decrease globally**
* Each user has their **own locked-in rate**

---

### 🧠 Core State & Accounting

```solidity
mapping(address => uint256) private s_userInterestRate;
mapping(address => uint256) private s_userLastUpdatedTimestamp;
uint256 private s_interestRate;
```

* `s_interestRate` → global rate for new depositors
* `s_userInterestRate` → rate applied to each user
* `s_userLastUpdatedTimestamp` → last interest realization

A fixed-point precision factor is used:

```solidity
uint256 private constant PRECISION_FACTOR = 1e18;
```

---

### 🔐 Access Control Pattern

The token uses **role-based minting & burning**:

```solidity
bytes32 private constant MINT_AND_BURN_ROLE;
```

* Only trusted protocol contracts (Vault, TokenPool) can mint/burn
* Owner assigns roles via `grantMintAndBurnRole`

This **separates monetary policy from user interaction**, improving safety.

---

### 📈 Interest Accrual Model

Interest is calculated **linearly over time**:

```
balance = principal × (1 + interestRate × timeElapsed)
```

Implemented via:

* `_calculateUserAccumulatedInterestSinceLastUpdate`
* `_mintAccruedInterest`

Interest is **minted on-demand** when users:

* Transfer tokens
* Mint
* Burn
* Bridge

This avoids global rebases and keeps gas usage bounded.

---

### 🔄 Transfers with Interest Realization

Both `transfer` and `transferFrom` are overridden to:

1. Mint accrued interest for sender & recipient
2. Preserve interest rate inheritance for new recipients
3. Support `type(uint256).max` as “transfer full balance”

This ensures balances are always correct before movement.

---

### ⚠️ Interest Rate Governance

```solidity
function setInterestRate(uint256 _newInterestRate)
```

* Only callable by owner
* **Interest rate can only decrease**
* Prevents retroactive yield increases
* Ensures predictable economics across chains

---

## 🌉 `RebaseTokenPool.sol` — Cross-Chain Bridge Logic

### 🎯 Purpose

This contract enables **cross-chain transfers of rebasing tokens** while **preserving each user’s interest rate**.

It extends Chainlink CCIP-style `TokenPool` logic.

---

### 🔥 `lockOrBurn` (Source Chain)

```solidity
function lockOrBurn(...)
```

Behavior:

1. Validates the bridge request
2. Fetches the user’s interest rate
3. Burns the tokens on the source chain
4. Encodes the interest rate into the cross-chain payload

This ensures interest data survives bridging.

---

### 🪙 `releaseOrMint` (Destination Chain)

```solidity
function releaseOrMint(...)
```

Behavior:

1. Validates incoming message
2. Decodes the user’s interest rate
3. Mints tokens to the receiver
4. Restores correct interest accrual on the destination chain

---

### 🔑 Key Pattern: Interest Snapshot Bridging

> Tokens are not just bridged by amount —
> **they are bridged with their economic state**.

This avoids yield manipulation and keeps cross-chain accounting consistent.

---

## 🏦 `Vault.sol` — ETH Deposit & Redemption

### 🎯 Purpose

The Vault is the **only user-facing entry point** for minting and redeeming rebase tokens against ETH.

---

### 💰 Deposits

```solidity
function deposit() external payable
```

* User deposits ETH
* Vault mints rebase tokens 1:1
* User receives tokens at the **current global interest rate**

ETH can also be sent directly via `receive()`.

---

### 🔥 Redemptions

```solidity
function redeem(uint256 _amount)
```

* Burns user tokens
* Sends back equivalent ETH
* Supports `type(uint256).max` to redeem full balance
* Uses `.call` for safe ETH transfers

---

### 🔐 Pattern: Vault-Gated Minting

Users **cannot mint directly**.
All minting flows through the Vault, enforcing protocol rules.

---

## 📁 `test/` — Testing Strategy

The `test/` folder validates **correctness, security, and cross-chain behavior**.

Typical coverage includes:

* Interest accrual correctness over time
* Transfer & inheritance of interest rates
* Mint/burn access control
* Vault deposit & redeem flows
* Cross-chain burn/mint symmetry
* Edge cases (`max uint`, zero balance, timestamp gaps)

Both **unit tests** (isolated logic) and **integration tests** (full flows) are expected.

---

## 📁 `script/` — Deployment & Interaction

The `script/` folder contains Foundry scripts used to:

### 🚀 Deployment

* Deploy `RebaseToken`
* Deploy `Vault`
* Deploy `RebaseTokenPool`
* Assign mint/burn roles
* Configure cross-chain allowlists

### 🔁 Interaction

* Deposit ETH
* Redeem tokens
* Simulate or execute bridge operations
* Inspect balances and interest rates

Scripts ensure **repeatable, deterministic deployments** across networks.

---

## 🧠 Key Design Patterns Summary

* **Lazy interest minting (no global rebases)**
* **Per-user interest rate snapshots**
* **Vault-gated supply control**
* **Role-based mint & burn**
* **CEI pattern for ETH transfers**
* **Cross-chain economic state preservation**

---

## ✅ Why This Architecture Works Well

* Scales without iterating holders
* Safe against interest manipulation
* Cross-chain compatible
* Audit-friendly separation of concerns
* Gas-efficient and deterministic
