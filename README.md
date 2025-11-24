# StealthSwap

A privacy-focused Automated Market Maker (AMM) protocol for synthetic Bitcoin (sBTC) transactions on the Stacks blockchain. StealthSwap integrates advanced privacy features to obscure transactional metadata while maintaining decentralized liquidity provision.

## Overview

StealthSwap is a decentralized exchange protocol that combines traditional AMM functionality with privacy-enhancing technologies. The protocol enables users to swap between STX and sBTC while protecting transaction details through stealth addresses, commitment schemes, and transaction mixing queues.

## Features

### Core AMM Functionality
- **Constant Product Market Maker**: Implements the x * y = k formula for automated token swaps
- **Liquidity Provision**: Users can provide liquidity and earn LP tokens representing their pool share
- **Fair Fee Structure**: 0.3% trading fee (30 basis points) distributed to liquidity providers
- **Slippage Protection**: Built-in minimum output checks to protect against unfavorable price movements
- **LP Token System**: Fungible tokens (stealthswap-lp-token) represent liquidity provider positions

### Privacy Features
- **Stealth Addresses**: Support for one-time addresses using compressed public keys (33 bytes)
- **Commitment Schemes**: Hash-based commitments (32 bytes) obscure transaction metadata
- **Transaction Mixing Queue**: Batches and mixes transactions to enhance anonymity
- **Anonymity Set Threshold**: Configurable minimum transaction count before mixing executes
- **Obfuscated Swap Records**: Only stores hashed metadata, not raw transaction details
- **Amount Commitments**: Hides actual transaction amounts from on-chain observers

### Security & Administration
- **Pool Pause Mechanism**: Emergency pause functionality for contract owner
- **Minimum Liquidity Lock**: Permanently locks 1000 units to prevent pool manipulation
- **Initialization Protection**: Prevents double initialization of the pool
- **Balance Verification**: Comprehensive checks for sufficient balances and valid amounts

## Technical Specifications

### Contract Details
- **Language**: Clarity
- **Blockchain**: Stacks
- **Clarity Version**: 3
- **Token Standard**: SIP-010 Fungible Token (LP tokens)

### Contract Parameters
- **Fee Rate**: 0.3% (3/1000)
- **Minimum Liquidity**: 1000 units (permanently locked)
- **Default Anonymity Threshold**: 5 transactions
- **Stealth Public Key Size**: 33 bytes (compressed)
- **Commitment Hash Size**: 32 bytes

### Data Structures

#### State Variables
- `pool-initialized`: Pool initialization status
- `reserve-stx`: STX reserve amount
- `reserve-sbtc`: sBTC reserve amount
- `total-lp-supply`: Total LP token supply
- `pool-paused`: Emergency pause status
- `mixer-pool-size`: Number of transactions in mixer
- `anonymity-set-threshold`: Minimum transactions for mixing
- `mixer-nonce`: Transaction mixer counter

#### Maps
- `liquidity-providers`: Tracks LP positions by principal
- `mixing-queue`: Stores pending transactions with privacy metadata
- `stealth-addresses`: Maps stealth public keys to metadata
- `swap-commitments`: Stores commitment hashes with fulfillment status

### Error Codes
- `u100`: Owner-only operation
- `u101`: Insufficient balance
- `u102`: Invalid amount
- `u103`: Slippage exceeded
- `u104`: Pool empty
- `u105`: Invalid pool
- `u106`: Already initialized
- `u107`: Not initialized
- `u108`: Zero liquidity
- `u109`: Invalid recipient

## Installation

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) (latest version)
- [Node.js](https://nodejs.org/) (v14 or higher)
- [Stacks CLI](https://docs.stacks.co/docs/nodes-and-miners/stacks-node-configuration) (optional)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd StealthSwap
```

2. Navigate to the contract directory:
```bash
cd StealthSwap_contract
```

3. Install dependencies:
```bash
npm install
```

4. Check contract syntax:
```bash
clarinet check
```

5. Run tests:
```bash
clarinet test
```

## Usage Examples

### Initialize the Pool

The contract owner must initialize the pool with initial reserves:

```clarity
(contract-call? .StealthSwap initialize-pool u1000000 u500000)
```

This initializes the pool with 1,000,000 STX and 500,000 sBTC.

### Add Liquidity

Provide liquidity to earn fees:

```clarity
(contract-call? .StealthSwap add-liquidity
  u100000    ;; STX amount
  u50000     ;; sBTC amount
  u70000)    ;; Minimum LP tokens expected
```

### Remove Liquidity

Withdraw liquidity and claim LP tokens:

```clarity
(contract-call? .StealthSwap remove-liquidity
  u50000     ;; LP tokens to burn
  u45000     ;; Minimum STX to receive
  u22000)    ;; Minimum sBTC to receive
```

### Privacy-Enhanced Swap: STX to sBTC

Execute a stealth swap with privacy features:

```clarity
(contract-call? .StealthSwap stealth-swap-stx-to-sbtc
  u10000                                    ;; STX input amount
  u4900                                     ;; Minimum sBTC output
  0x1234567890abcdef...                     ;; 32-byte commitment hash
  0x02abcdef1234567890...)                  ;; 33-byte stealth public key
```

### Privacy-Enhanced Swap: sBTC to STX

Execute a reverse stealth swap:

```clarity
(contract-call? .StealthSwap stealth-swap-sbtc-to-stx
  u5000                                     ;; sBTC input amount
  u9800                                     ;; Minimum STX output
  0xfedcba0987654321...                     ;; 32-byte commitment hash
  0x03fedcba0987654321...)                  ;; 33-byte stealth public key
```

### Claim Stealth Swap

Claim a stealth swap with proof:

```clarity
(contract-call? .StealthSwap claim-stealth-swap
  0x02abcdef1234567890...                   ;; Stealth public key
  0x1234567890abcdef...)                    ;; Commitment hash
```

### Query Pool Information

Get current reserves:

```clarity
(contract-call? .StealthSwap get-reserves)
```

Get LP token balance:

```clarity
(contract-call? .StealthSwap get-lp-balance 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

Quote a swap:

```clarity
(contract-call? .StealthSwap quote-swap
  u10000     ;; Amount in
  u1000000   ;; Reserve in
  u500000)   ;; Reserve out
```

Get mixer statistics:

```clarity
(contract-call? .StealthSwap get-mixer-stats)
```

Verify a commitment:

```clarity
(contract-call? .StealthSwap verify-commitment 0x1234567890abcdef...)
```

## Contract Functions Documentation

### Public Functions

#### `initialize-pool`
Initializes the liquidity pool with initial reserves. Can only be called once by the contract owner.

**Parameters:**
- `initial-stx` (uint): Initial STX reserve amount
- `initial-sbtc` (uint): Initial sBTC reserve amount

**Returns:** `(response uint uint)` - Initial liquidity amount or error code

#### `add-liquidity`
Adds liquidity to the pool and mints LP tokens.

**Parameters:**
- `stx-amount` (uint): Amount of STX to add
- `sbtc-amount` (uint): Amount of sBTC to add
- `min-lp-tokens` (uint): Minimum LP tokens to receive (slippage protection)

**Returns:** `(response uint uint)` - LP tokens minted or error code

#### `remove-liquidity`
Removes liquidity from the pool by burning LP tokens.

**Parameters:**
- `lp-tokens` (uint): Amount of LP tokens to burn
- `min-stx` (uint): Minimum STX to receive
- `min-sbtc` (uint): Minimum sBTC to receive

**Returns:** `(response {stx: uint, sbtc: uint} uint)` - Amounts received or error code

#### `stealth-swap-stx-to-sbtc`
Executes a privacy-enhanced swap from STX to sBTC with stealth address and commitment.

**Parameters:**
- `stx-in` (uint): STX input amount
- `min-sbtc-out` (uint): Minimum sBTC output (slippage protection)
- `commitment-hash` (buff 32): Transaction commitment hash
- `stealth-pubkey` (buff 33): Stealth address public key

**Returns:** `(response uint uint)` - sBTC output amount or error code

#### `stealth-swap-sbtc-to-stx`
Executes a privacy-enhanced swap from sBTC to STX with stealth address and commitment.

**Parameters:**
- `sbtc-in` (uint): sBTC input amount
- `min-stx-out` (uint): Minimum STX output (slippage protection)
- `commitment-hash` (buff 32): Transaction commitment hash
- `stealth-pubkey` (buff 33): Stealth address public key

**Returns:** `(response uint uint)` - STX output amount or error code

#### `claim-stealth-swap`
Claims a previously executed stealth swap by providing proof.

**Parameters:**
- `stealth-pubkey` (buff 33): Stealth address public key
- `commitment-hash` (buff 32): Transaction commitment hash

**Returns:** `(response uint uint)` - Committed amount or error code

#### `pause-pool`
Emergency pause function. Owner-only.

**Parameters:**
- `paused` (bool): Pause status

**Returns:** `(response bool uint)` - Success or error code

#### `set-anonymity-threshold`
Updates the anonymity set threshold for mixing. Owner-only.

**Parameters:**
- `threshold` (uint): New threshold value

**Returns:** `(response bool uint)` - Success or error code

### Read-Only Functions

#### `get-reserves`
Returns current pool reserves.

**Returns:** `(response {stx: uint, sbtc: uint} uint)`

#### `get-lp-balance`
Returns LP token balance for a provider.

**Parameters:**
- `provider` (principal): Address to query

**Returns:** `(response uint uint)`

#### `get-total-supply`
Returns total LP token supply.

**Returns:** `(response uint uint)`

#### `quote-swap`
Calculates output amount for a given input (price quote).

**Parameters:**
- `amount-in` (uint): Input amount
- `reserve-in` (uint): Input token reserve
- `reserve-out` (uint): Output token reserve

**Returns:** `(response uint uint)` - Expected output amount

#### `is-initialized`
Checks if pool is initialized.

**Returns:** `(response bool uint)`

#### `is-paused`
Checks if pool is paused.

**Returns:** `(response bool uint)`

#### `get-mixer-stats`
Returns privacy mixer statistics.

**Returns:** `(response {pool-size: uint, anonymity-threshold: uint, total-commitments: uint} uint)`

#### `is-stealth-address-used`
Checks if a stealth address has been used.

**Parameters:**
- `stealth-pubkey` (buff 33): Stealth public key

**Returns:** `(response bool uint)`

#### `verify-commitment`
Verifies if a commitment exists and its status.

**Parameters:**
- `commitment-hash` (buff 32): Commitment hash

**Returns:** `(response {exists: bool, block-height: uint, fulfilled: bool} uint)`

#### `get-mixing-status`
Returns mixing queue status for a transaction.

**Parameters:**
- `nonce` (uint): Transaction nonce

**Returns:** `(optional {amount: uint, token-type: (string-ascii 10), timestamp: uint, mixed: bool})`

## Deployment Guide

### Devnet Deployment

1. Start local devnet:
```bash
clarinet integrate
```

2. Deploy contract:
```bash
clarinet deployments generate --devnet
clarinet deployments apply -p deployments/devnet.yaml
```

### Testnet Deployment

1. Configure testnet settings in `settings/Testnet.toml`

2. Generate deployment plan:
```bash
clarinet deployments generate --testnet
```

3. Deploy to testnet:
```bash
clarinet deployments apply -p deployments/testnet.yaml
```

### Mainnet Deployment

1. Configure mainnet settings in `settings/Mainnet.toml`

2. Review deployment plan:
```bash
clarinet deployments generate --mainnet
```

3. Deploy to mainnet (requires STX for fees):
```bash
clarinet deployments apply -p deployments/mainnet.yaml
```

### Post-Deployment Steps

1. Initialize the pool with initial liquidity:
```bash
clarinet console
(contract-call? .StealthSwap initialize-pool <stx-amount> <sbtc-amount>)
```

2. Verify deployment:
```bash
(contract-call? .StealthSwap is-initialized)
(contract-call? .StealthSwap get-reserves)
```

3. Set anonymity threshold (optional):
```bash
(contract-call? .StealthSwap set-anonymity-threshold u10)
```

## Security Considerations

### Privacy Features

- **Stealth Addresses**: One-time addresses prevent address reuse and transaction linking
- **Commitment Schemes**: Pre-commitments obscure transaction details until claim time
- **Mixing Queue**: Batching transactions increases anonymity set size
- **Metadata Obfuscation**: Only hashes stored on-chain, not raw transaction data

### Security Best Practices

1. **Slippage Protection**: Always set reasonable minimum output amounts to protect against front-running
2. **Commitment Security**: Generate cryptographically secure random values for commitments
3. **Stealth Key Management**: Securely store stealth key derivation parameters
4. **Pool Initialization**: Ensure adequate initial liquidity to prevent price manipulation
5. **Emergency Pause**: Contract owner should monitor for suspicious activity

### Known Limitations

- **Centralized Pause**: Owner can pause the pool in emergencies
- **Minimum Liquidity Lock**: Initial 1000 units permanently locked
- **Anonymity Set**: Privacy guarantees increase with more transactions in the mixing queue
- **No Token Transfer**: sBTC transfers not implemented (requires integration with sBTC token contract)
- **Square Root Approximation**: LP token calculation uses iterative approximation (limited precision)

### Audit Status

This contract has not been professionally audited. Use at your own risk. Consider the following before deployment:

- Conduct thorough testing on testnet
- Perform security audit by qualified auditors
- Review privacy assumptions and guarantees
- Validate stealth address implementation
- Test edge cases for LP token calculation

## Development

### Testing

Run the test suite:
```bash
clarinet test
```

Run specific test:
```bash
clarinet test --filter <test-name>
```

### Code Coverage

Check code coverage:
```bash
clarinet test --coverage
```

### Console Testing

Interactive testing:
```bash
clarinet console
```

Example console commands:
```clarity
;; Check contract
::describe .StealthSwap

;; Test initialization
(contract-call? .StealthSwap initialize-pool u1000000 u500000)

;; Add liquidity
(contract-call? .StealthSwap add-liquidity u100000 u50000 u1)

;; Get reserves
(contract-call? .StealthSwap get-reserves)
```

## Privacy Architecture

### Transaction Flow

1. **Commitment Phase**: User generates commitment hash and stealth public key
2. **Swap Execution**: Transaction added to mixing queue with obfuscated metadata
3. **Mixing Phase**: Transaction batched with others to increase anonymity set
4. **Claim Phase**: User proves ownership of stealth address to claim funds

### Anonymity Guarantees

- **k-anonymity**: Minimum threshold of transactions before mixing (configurable)
- **Unlinkability**: Stealth addresses prevent transaction graph analysis
- **Amount Hiding**: Commitments obscure transaction amounts
- **Temporal Privacy**: Mixing queue delays and batches transactions

### Privacy Limitations

- **On-chain Timing**: Block timestamps are publicly visible
- **Amount Correlation**: Unique amounts may be linkable across transactions
- **Pool Size**: Small pools offer less privacy than large ones
- **Network Analysis**: IP address correlation possible at network layer

## Contributing

Contributions are welcome. Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request with detailed description

## License

This project is provided as-is for educational and research purposes. Review the LICENSE file for details.

## Resources

- [Clarity Language Documentation](https://docs.stacks.co/clarity)
- [Stacks Blockchain Documentation](https://docs.stacks.co/)
- [Clarinet Documentation](https://github.com/hirosystems/clarinet)
- [SIP-010 Fungible Token Standard](https://github.com/stacksgov/sips/blob/main/sips/sip-010/sip-010-fungible-token-standard.md)
- [AMM Design Patterns](https://uniswap.org/whitepaper.pdf)

## Contact

For questions, issues, or contributions, please open an issue on the project repository.

## Disclaimer

This software is experimental and provided "as is" without warranty of any kind. The privacy features are designed to obscure transaction metadata but do not provide absolute anonymity. Users should understand the privacy guarantees and limitations before using this protocol with real funds. The contract has not been audited and may contain bugs or vulnerabilities.
