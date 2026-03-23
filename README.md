# Solana Arbitrage On-Chain Program

## Overview

This Solana on-chain program implements an **arbitrage bot** that exploits price differences across multiple decentralized exchanges (DEXs) on the Solana blockchain. The program uses **Cross-Program Invocation (CPI)** to interact with various AMM protocols, enabling atomic arbitrage execution within a single transaction.

### Supported DEX Integrations

- **Orca (Whirlpool)** - Concentrated liquidity pools
- **Raydium AMM V4** - Constant product AMM with Serum integration
- **Meteora DLMM** - Dynamic liquidity market maker
- **Jupiter Aggregator** - Route-based swap aggregation
- Extensible architecture for adding more DEXs

## Features

- Multi-DEX arbitrage execution across Orca, Raydium, Meteora, and Jupiter
- Atomic swap execution using Cross-Program Invocation (CPI)
- State management for tracking swap history and authority
- Modular swap implementations for easy DEX integration
- Built with Anchor framework for type safety and developer experience
- Comprehensive error handling for failed swaps and invalid states

## Architecture

The program is organized into the following modules:

- **lib.rs** - Main program entry point with instruction handlers
- **state/** - Account state definitions
  - `arbitrage_state.rs` - Arbitrage tracking and route planning
  - `swap_state.rs` - Raydium swap state management
- **swaps/** - DEX-specific swap implementations
  - `orca.rs` - Whirlpool concentrated liquidity swaps
  - `raydium.rs` - Raydium AMM V4 integration
  - `meteora.rs` - Meteora DLMM swaps
  - `jupiter.rs` - Jupiter aggregator routing
- **error/** - Custom error definitions for swap failures

## Prerequisites

- Rust 1.70+ (via [rustup](https://rustup.rs/))
- Solana CLI 1.16.15 ([Installation guide](https://docs.solana.com/cli/install-solana-cli-tools))
- Anchor CLI 0.28.0 ([Installation guide](https://www.anchor-lang.com/docs/installation))
- Node.js 16+ and Yarn for testing
- Solana cluster access (Devnet, Testnet, or Mainnet-Beta)

## Building and Deploying

1. Clone the repository:
```bash
git clone <repository-url>
cd arbitrage-onchain
```

2. Install dependencies:
```bash
yarn install
```

3. Build the program:
```bash
anchor build
```

4. Run tests:
```bash
anchor test
```

5. Deploy to Devnet:
```bash
anchor deploy --provider.cluster devnet
```

6. Update the program ID in `Anchor.toml` and `lib.rs` with your deployed program ID

## Usage

### Initialize Swap State

Before executing swaps, initialize the Raydium swap state:

```typescript
await program.methods
  .initializeRaydiumSwapState()
  .accounts({
    swapState: swapStatePDA,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();
```

### Execute Swaps

The program provides four swap instructions:

1. **Orca Swap** - Swap through Orca Whirlpool
2. **Raydium Swap** - Swap through Raydium AMM V4
3. **Meteora Swap** - Swap through Meteora DLMM
4. **Jupiter Swap** - Swap through Jupiter with custom routing

Example Orca swap:

```typescript
await program.methods
  .orcaSwap(amountIn, minimumAmountOut)
  .accounts({
    tokenProgram: TOKEN_PROGRAM_ID,
    tokenAuthority: wallet.publicKey,
    whirlpool: whirlpoolAddress,
    // ... other accounts
  })
  .rpc();
```

## Program Instructions

### 1. initialize_raydium_swap_state
Initializes the swap state account for tracking Raydium operations.

### 2. orca_swap
Executes a swap through Orca Whirlpool using CPI.
- Parameters: `amount_in`, `minimum_amount_out`

### 3. raydium_swap
Executes a swap through Raydium AMM V4 with Serum integration.
- Parameters: `amount_in`, `minimum_amount_out`

### 4. meteora_swap
Executes a swap through Meteora DLMM pools.
- Parameters: `amount_in`, `minimum_amount_out`

### 5. jupiter_swap
Executes a swap through Jupiter aggregator with custom routing.
- Parameters: `amount_in`, `minimum_amount_out`, `route_data`

## Cross-Program Invocation (CPI)

Each swap module uses CPI to interact with external DEX programs:

- **Orca**: Direct CPI to Whirlpool program with tick arrays and oracle
- **Raydium**: CPI with Serum market integration for order book access
- **Meteora**: CPI using the dynamic-amm SDK for vault operations
- **Jupiter**: CPI with flexible routing data for multi-hop swaps

## Error Handling

The program defines custom errors in `error/error.rs`:

- `NoProfit` - Transaction would result in no profit
- `InvalidState` - Swap attempted with invalid state
- `NotEnoughFunds` - Insufficient balance for swap
- `RaydiumSwapFailed` - Raydium CPI call failed
- `InvalidRaydiumPool` - Invalid Raydium pool configuration

## Security Considerations

- All external accounts are validated by their respective DEX programs
- Token transfers are atomic within transactions
- Minimum output amounts protect against slippage
- Authority checks ensure only authorized users can execute swaps
- State accounts use PDA (Program Derived Address) for security

## Project Structure

```
programs/arbitrage-onchain/
├── src/
│   ├── lib.rs                    # Main program entry
│   ├── ix_data.rs               # Instruction data structures
│   ├── constants/               # Program constants
│   ├── error/                   # Error definitions
│   ├── state/                   # Account state structs
│   │   ├── arbitrage_state.rs  # Arbitrage tracking
│   │   └── swap_state.rs       # Swap state management
│   └── swaps/                   # DEX integrations
│       ├── orca.rs             # Orca Whirlpool
│       ├── raydium.rs          # Raydium AMM V4
│       ├── meteora.rs          # Meteora DLMM
│       └── jupiter.rs          # Jupiter Aggregator
└── Cargo.toml
```

## Contributing

Contributions are welcome! To add a new DEX integration:

1. Create a new module in `src/swaps/`
2. Implement the swap accounts struct and process_swap method
3. Add the instruction handler in `lib.rs`
4. Export the module in `swaps/mod.rs`

## References

- [Anchor Framework](https://www.anchor-lang.com/)
- [Solana Program Library](https://spl.solana.com/)
- [Orca Whirlpool SDK](https://github.com/orca-so/whirlpools)
- [Raydium SDK](https://github.com/raydium-io/raydium-sdk)
- [Meteora DLMM](https://github.com/MeteoraAg/dlmm-sdk)
- [Jupiter Aggregator](https://docs.jup.ag/)