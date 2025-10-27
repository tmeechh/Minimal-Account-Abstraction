> [!IMPORTANT]  
> This repo is for **educational and demo purposes only** — it is meant to help you and others understand Account Abstraction (AA) from both the **EVM** and **zkSync** perspective.  

# Account Abstraction

<br/>
<p align="center">
<img src="./img/ethereum/account-abstraction-again.png" width="500" alt="aa">
</p>
<br/>

- [Account Abstraction](#account-abstraction)
  - [What is Account Abstraction?](#what-is-account-abstraction)
  - [What's this repo show?](#whats-this-repo-show)
  - [What does this repo not show?](#what-does-this-repo-not-show)
- [Getting Started](#getting-started)
  - [Requirements](#requirements)
  - [Installation](#installation)
- [Quickstart](#quickstart)
  - [Vanilla Foundry](#vanilla-foundry)
    - [Deploy - Arbitrum](#deploy---arbitrum)
    - [User operation - Arbitrum](#user-operation---arbitrum)
  - [zkSync Foundry](#zksync-foundry)
    - [Deploy - zkSync local network](#deploy---zksync-local-network)
      - [Additional Requirements](#additional-requirements)
      - [Setup - local node](#setup---local-node)
      - [Deploy - local node](#deploy---local-node)
    - [Deploy - zkSync Sepolia or Mainnet](#deploy---zksync-sepolia-or-mainnet)
- [Example Deployments](#example-deployments)
  - [zkSync (Sepolia)](#zksync-sepolia)
  - [Ethereum (Arbitrum)](#ethereum-arbitrum)
- [Account Abstraction zkSync Contract Deployment Flow](#account-abstraction-zksync-contract-deployment-flow)
  - [First time](#first-time)
  - [Subsequent times](#subsequent-times)
- [FAQ](#faq)
  - [What if I don't add the contract hash to factory deps?](#what-if-i-dont-add-the-contract-hash-to-factory-deps)
  - [Why can't we do these deployments with foundry or cast?](#why-cant-we-do-these-deployments-with-foundry-or-cast)
  - [Why can I use `forge create --legacy` to deploy a regular contract?](#why-can-i-use-forge-create---legacy-to-deploy-a-regular-contract)
- [Acknowledgements](#acknowledgements)
- [Disclaimer](#disclaimer)

## What is Account Abstraction?

EoAs (Externally Owned Accounts) are now smart contracts.  
That’s literally the idea behind **Account Abstraction (AA)** — turning regular wallets (like MetaMask accounts) into programmable smart contracts.

But what does that mean in practice?

Traditionally, every transaction in Web3 originates from a **private key** (your wallet). With Account Abstraction, that authorization logic can now be **defined by code** — meaning your wallet can follow smart rules like:
- Multisig or social recovery
- Gasless transactions
- Custom signature validation (biometric, session keys, etc.)

> “Account abstraction means that not only the execution of a transaction can be arbitrarily complex computation logic as specified by the EVM, but also the authorization logic.”  
> — [Vitalik Buterin](https://ethereum-magicians.org/t/implementing-account-abstraction-as-part-of-eth1-x/4020)

Helpful references:  
- [EntryPoint Contract v0.6](https://etherscan.io/address/0x5ff137d4b0fdcd49dca30c7cf57e578a026d2789)  
- [EntryPoint Contract v0.7](https://etherscan.io/address/0x0000000071727De22E5E9d8BAf0edAc6f37da032)  
- [zkSync AA Transaction Flow](https://docs.zksync.io/build/developer-reference/account-abstraction.html#the-transaction-flow)

---

## What's this repo show?

This repo provides **two minimal Account Abstraction examples**:  

1. A minimal **EVM "Smart Wallet"** using alt-mempool AA  
   - It even sends a transaction to the official `EntryPoint.sol` contract.

2. A minimal **zkSync "Smart Wallet"** using **native AA**  
   - zkSync uses its own native Account Abstraction model, slightly different from ERC-4337.  
   - The transaction here is also sent through the alt-mempool.

It’s designed to show you **the absolute basics** of how Account Abstraction wallets are deployed and how user operations (userOps) are processed across different chains.

---

## What does this repo not show?

This repo intentionally keeps things simple and doesn’t cover:  
1. Sending userOps directly to the alt-mempool.  
   - You can explore this further in the [Alchemy documentation](https://alchemy.com/?a=673c802981).  

---

# Getting Started 

## Requirements

Before you start, make sure these tools are installed:

- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)  
  - Test with: `git --version`
- [foundry](https://getfoundry.sh/)  
  - Test with: `forge --version`
- [foundry-zksync](https://github.com/matter-labs/foundry-zksync)  
  - Test with: `forge-zksync --help`

---

## Installation

```bash
git clone https://github.com/tmeechh/Minimal-Account-Abstraction
cd Minimal-Account-Abstraction
make
```

---

# Quickstart 

## Vanilla Foundry

```bash
foundryup
make test
```

### Deploy - Arbitrum

```bash
make deployEth
```

### User operation - Arbitrum

```bash
make sendUserOp
```

---

## zkSync Foundry

```bash
foundryup-zksync
make zkbuild
make zktest
```

### Deploy - zkSync local network

#### Additional Requirements
Install and verify the following:

- [npx & npm](https://docs.npmjs.com/cli/v10/commands/npm-install)  
- [yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable)  
- [docker](https://docs.docker.com/engine/install/)  

Make sure Docker is running correctly (`docker --info` should show no errors).

Then install dependencies:

```bash
yarn
```

#### Setup - local node

Start a local zkSync node:

```bash
# Select “in memory node” when prompted
npx zksync-cli dev start
```

#### Deploy - local node

> [!IMPORTANT]  
> **Never** use a private key with real funds in plaintext. Use test keys only.

```bash
# Setup your .env file (check .env.example for format)
make zkdeploy
```

> Note: Account abstraction transactions don’t work on local networks because system contracts aren’t available locally.

---

### Deploy - zkSync Sepolia or Mainnet

1. Make sure your wallet has at least **0.01 zkSync ETH**.  
2. Add your `PRIVATE_KEY` and `PRIVATE_KEY_PASSWORD` to `.env`. Then run:

```bash
make encryptKey
```

> [!IMPORTANT]  
> Delete your private key and password from `.env` after encrypting!  
> Never upload `.encryptedKey.json` to GitHub.

3. In `DeployZkMinimal.ts` and `SendAATx.ts`, **uncomment** the section for Sepolia or Mainnet (depending on which you want to use).

```javascript
// // Sepolia - uncomment to use
```

4. Deploy your contract:

```bash
make zkdeploy
```

You should see output similar to:

```
zkMinimalAccount deployed to: 0x4768d649Da9927a8b3842108117eC0ca7Bc6953f
With transaction hash: 0x103f6d894c20620dc632896799960d06ca37e722d20682ca824d428579ba157c
```

5. Copy the deployed address into `ZK_MINIMAL_ADDRESS` inside `SendAATx.ts`.  
6. Fund the account with **0.002 zkSync ETH**.  
7. Send an Account Abstraction transaction:

```bash
make sendTx
```

Output example:

```
Let's do this!
Setting up contract details...
The owner of this minimal account is:  0x643315C9Be056cDEA171F4e7b2222a4ddaB9F88D
Populating transaction...
Signing transaction...
Transaction sent from minimal account with hash 0xec7800e3a01d5ba5e472396127b656f7058cdcc5a1bd292b2b49f76aa19548c8
The account's nonce after the first tx is 1
```

---

# Example Deployments

## zkSync (Sepolia)
- [ZkMinimal Account (Sepolia)](https://sepolia.explorer.zksync.io/address/0xCB38Bdc1527c3F69E13701328546cA6FE23C5691)
- [USDC Approval via native zkSync AA (Sepolia)](https://sepolia.explorer.zksync.io/tx/0x43224b566a0b7497a26c57ab0fcea7d033dccd6cd6e16004523be0ce14fbd0fd)
- [Contract Deployer](https://explorer.zksync.io/address/0x0000000000000000000000000000000000008006)

## Ethereum (Arbitrum)
- [Minimal Account](https://arbiscan.io/address/0x03Ad95a54f02A40180D45D76789C448024145aaF#code)
- [USDC Approval via EntryPoint](https://arbiscan.io/tx/0x03f99078176ace63d36c5d7119f9f1c8a74da61516616c43593162ff34d1154b#eventlog)

---

# Account Abstraction zkSync Contract Deployment Flow

## First time
When deploying your AA contract for the first time:

1. Call `createAccount` or `create2Account` on the `CONTRACT_DEPLOYER` system contract.  
2. It deploys the contract to **L1** and:  
   - Marks its hash in `KnownCodesStorage`.  
   - Registers it as an AA contract.  
3. [Example transaction](https://sepolia.explorer.zksync.io/tx/0xec0d587903415b2785d542f8b41c21b82ad0613c226a8c83376ec2b8f90ffdd0#eventlog) — notice the 6 logs emitted.

## Subsequent times
1. When deploying again, `CONTRACT_DEPLOYER` checks if the hash was used before.  
2. It links this new address to the same original code hash.  
3. [Example transaction](https://sepolia.explorer.zksync.io/tx/0xe7a2a895d9854db5a6cc60df60524852d9957dd17adcc5720749f60b4da3eba7) — this time only 3 logs emitted.

---

# FAQ

## What if I don't add the contract hash to factory deps? 
Your transaction will **revert**.  
The `ContractDeployer` verifies the hash via `KnownCodesStorage`, which tracks all deployed contract hashes on zkSync.

## Why can't we do these deployments with foundry or cast? 
Because Foundry and Cast currently don’t support:
- `factoryDeps` transaction field  
- Type `113` transactions (used in zkSync)

## Why can I use `forge create --legacy` to deploy a regular contract?
The `foundry-zksync` plugin automatically detects legacy deployments (type 0 transactions) and routes them properly through the deployer system contract.  
However, it doesn’t yet handle EIP-1559 or AA-style creation transactions.

---

# Acknowledgements 
Big thanks to the following for their foundational work and resources:
- [Types of AAs on different chains](https://www.bundlebear.com/factories/all)
- [eth-infinitism](https://github.com/eth-infinitism/account-abstraction/)
- [Dan Nolan](https://www.youtube.com/watch?v=b4KWkIAPa3U)  
  - [Twitter Video](https://x.com/BeingDanNolan/status/1795848790043218029)
- [zerodevapp](https://github.com/zerodevapp/kernel/)
- [Alchemy LightAccount](https://github.com/alchemyplatform/light-account/)

---

# Disclaimer
*This project is for learning and experimentation purposes only. It has not undergone any security audit. Do not use it with real funds.*

To run a specific zk test manually:
```bash
forge test --mt testZkValidateTransaction --zksync --system-mode=true
```
