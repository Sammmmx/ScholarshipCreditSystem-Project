# Scholarship Credit System

## Overview
A decentralized scholarship credit management system built in Solidity. Allows an institution to distribute credits to students who can spend them at registered merchants. Modernized from an older version with gas optimization and custom errors.

## Contract
- ScholarshipCreditSystem.sol — Core contract

## Features
- Owner grants scholarship credits to students
- Register and deregister merchants
- Students spend credits only at registered merchants
- Revoke scholarships and return credits to pool
- Gas optimized — replaced all array loops with mappings
- Custom errors throughout
- Events on every state change
- Role based access — owner, student, merchant

## Tech Stack
- Solidity ^0.8.26
- Hardhat
- Ethers.js
- Chai

### Installation
npm install

### Run Tests
npx hardhat test

### Deploy
npx hardhat ignition deploy ignition/modules/Scholarship.js --network sepolia

## Deployed Contract
- Network: Sepolia Testnet
- Address: 0xcA606d4184b148Ee7EEA89A74480Fc3001a36808
- Verified on: Etherscan - https://sepolia.etherscan.io/address/0xcA606d4184b148Ee7EEA89A74480Fc3001a36808

## Test Coverage
Tests passing covering:
- grantScholarship access control and validations
- registerMerchant and deregisterMerchant
- revokeScholarship and credit return
- spend function with role checks
- checkBalance for owner, student and merchant
- Event emission for all functions

## License
MIT
