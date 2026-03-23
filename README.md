# Solana On-Chain Arbitrage Program

## Overview

An on-chain arbitrage solution built for Solana that capitalizes on pricing inefficiencies between decentralized exchanges. This program leverages **Cross-Program Invocation (CPI)** to communicate with multiple AMM protocols, allowing for atomic arbitrage trades to be completed in one transaction.

### Integrated DEX Platforms

- **Orca (Whirlpool)** - Pools with concentrated liquidity
- **Raydium AMM V4** - Constant product market maker integrated with Serum
- **Meteora DLMM** - Market maker with dynamic liquidity
- **Jupiter Aggregator** - Swap aggregation based on routing
- Flexible design supports additional DEX integrations

## Features

- Arbitrage execution spanning Orca, Raydium, Meteora, and Jupiter
- Atomic swap operations via Cross-Program Invocation
- Tracking mechanisms for swap history and authorization
- Swap implementations organized by DEX for straightforward integration
- Developed using Anchor framework for enhanced type safety and developer productivity
- Robust error management for swap failures and state validation issues

## Architecture

The codebase is structured across these modules:

- **lib.rs** - Program entry with instruction processing
- **state/** - Definitions for account state
  - `arbitrage_state.rs` - Route planning and arbitrage metrics
  - `swap_state.rs` - State management for Raydium operations
- **swaps/** - DEX-specific integration logic
  - `orca.rs` - Whirlpool concentrated liquidity operations
  - `raydium.rs` - Raydium AMM V4 connectivity
  - `meteora.rs` - Meteora DLMM operations
  - `jupiter.rs` - Jupiter aggregator route handling
- **error/** - Error type definitions for swap operations

## Prerequisites

- Rust 1.70+ (install via [rustup](https://rustup.rs/))
- Solana CLI 1.16.15 (see [Installation guide](https://docs.solana.com/cli/install-solana-cli-tools))
- Anchor CLI 0.28.0 (see [Installation guide](https://www.anchor-lang.com/docs/installation))
- Node.js 16+ with Yarn for running tests
- Access to a Solana cluster (Devnet, Testnet, or Mainnet-Beta)

## Building and Deploying

1. Clone this repository:
```bash
git clone <repository-url>
cd arbitrage-onchain
```

2. Install required dependencies:
```bash
yarn install
```

3. Compile the program:
```bash
anchor build
```

4. Execute tests:
```bash
anchor test
```

5. Deploy to the Devnet cluster:
```bash
anchor deploy --provider.cluster devnet
```

6. Replace the program ID in both `Anchor.toml` and `lib.rs` with your deployment address

## Usage

### Initialize Swap State

Set up the Raydium swap state before performing any swaps:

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

Four distinct swap instructions are available:

1. **Orca Swap** - Execute trades via Orca Whirlpool
2. **Raydium Swap** - Execute trades via Raydium AMM V4
3. **Meteora Swap** - Execute trades via Meteora DLMM
4. **Jupiter Swap** - Execute trades via Jupiter with routing customization

Example for executing an Orca swap:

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
Creates the swap state account for monitoring Raydium transactions.

### 2. orca_swap
Performs a swap via Orca Whirlpool through CPI.
- Parameters: `amount_in`, `minimum_amount_out`

### 3. raydium_swap
Performs a swap via Raydium AMM V4 with Serum connectivity.
- Parameters: `amount_in`, `minimum_amount_out`

### 4. meteora_swap
Performs a swap via Meteora DLMM pool infrastructure.
- Parameters: `amount_in`, `minimum_amount_out`

### 5. jupiter_swap
Performs a swap via Jupiter aggregator with routing customization.
- Parameters: `amount_in`, `minimum_amount_out`, `route_data`

## Cross-Program Invocation (CPI)

Every swap module communicates with external DEX programs through CPI:

- **Orca**: Direct invocation to Whirlpool program including tick arrays and oracle data
- **Raydium**: Invocation with Serum market connectivity for order book interaction
- **Meteora**: Invocation utilizing the dynamic-amm SDK for vault management
- **Jupiter**: Invocation with adaptable routing data for multi-step swaps

## Error Handling

Custom error types are defined in `error/error.rs`:

- `NoProfit` - Trade would not generate profit
- `InvalidState` - Swap operation attempted with corrupted state
- `NotEnoughFunds` - Account balance insufficient for swap
- `RaydiumSwapFailed` - Raydium CPI invocation unsuccessful
- `InvalidRaydiumPool` - Raydium pool setup is invalid

## Security Considerations

- External account validation is performed by respective DEX programs
- Token operations execute atomically within single transactions
- Minimum output parameters provide slippage protection
- Authorization verification ensures only permitted users execute swaps
- State accounts leverage PDA (Program Derived Address) for enhanced security

## Project Structure

```
programs/arbitrage-onchain/
├── src/
│   ├── lib.rs                    # Program entry point
│   ├── ix_data.rs               # Instruction data definitions
│   ├── constants/               # Constant values
│   ├── error/                   # Error type definitions
│   ├── state/                   # Account state structures
│   │   ├── arbitrage_state.rs  # Arbitrage metrics tracking
│   │   └── swap_state.rs       # Swap state handling
│   └── swaps/                   # DEX integration modules
│       ├── orca.rs             # Orca Whirlpool integration
│       ├── raydium.rs          # Raydium AMM V4 integration
│       ├── meteora.rs          # Meteora DLMM integration
│       └── jupiter.rs          # Jupiter Aggregator integration
└── Cargo.toml
```

## Contributing

We welcome new contributions! To integrate an additional DEX:

1. Add a new module file in `src/swaps/`
2. Define the swap accounts structure and implement process_swap logic
3. Register the instruction handler in `lib.rs`
4. Export your module through `swaps/mod.rs`

## References

- [Anchor Framework](https://www.anchor-lang.com/)
- [Solana Program Library](https://spl.solana.com/)
- [Orca Whirlpool SDK](https://github.com/orca-so/whirlpools)
- [Raydium SDK](https://github.com/raydium-io/raydium-sdk)
- [Meteora DLMM](https://github.com/MeteoraAg/dlmm-sdk)
- [Jupiter Aggregator](https://docs.jup.ag/)
