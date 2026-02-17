# Stablee
# Soroban Pausable Token Wrapper – Admin-Controlled Token Interface on Stellar

[![Stellar](https://img.shields.io/badge/Built%20on-Stellar-blue?logo=stellar)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/Smart%20Contracts-Soroban-orange)](https://soroban.stellar.org)
[![Rust](https://img.shields.io/badge/Language-Rust-red?logo=rust)](https://www.rust-lang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**A secure, admin-controlled wrapper interface for Stellar/Soroban tokens.**  
Adds pausable transfers, ownership management, and address blacklisting on top of any existing token contract — without holding funds. Users interact with the underlying token directly, but calls can be gated/enforced through this wrapper for compliance, emergency controls, or governance.

This open-source project is designed for the **Stellar Wave Program** on Drips Network — funded by the Stellar Development Foundation (SDF) to accelerate secure Soroban tooling.

## ✨ Key Features

- Pause/unpause token transfers globally (admin-only)
- Ownable pattern: transfer ownership, renounce ownership
- Blacklist addresses (block transfers to/from listed accounts)
- Rich event emission (pause toggled, ownership changed, blacklist added/removed)
- Read functions: is_paused(), owner(), is_blacklisted()
- No token custody — zero balance changes in the wrapper contract
- Full unit & integration tests (auth, pause enforcement, blacklist checks)

**Roadmap**  
- Role-based access (multiple admins, moderators)  
- Timelock on pause/unpause  
- Recovery mechanism for frozen assets  
- TS/JS helper library for frontend integration  
- Compliance hooks (e.g., KYC oracle check)

## Why This Repo for Stellar Wave / Drips?

Token control primitives are critical for compliant DeFi, remittances, and institutional use on Stellar/Soroban. As maintainer, I plan to onboard this repo to Stellar Wave → seed scoped issues → reward community contributions.

- **Issue focus**: Security hardening, more tests (fuzzing, reentrancy), role extensions, events, oracle integrations, docs, and invocation examples.
- **Planned labels**: `good first issue` (Trivial ~100 Points), `Medium` (~150 Points), `High` (~200 Points) — managed via Drips dashboard.
- **Contributor rewards**: USDC on Stellar for merged PRs in active Waves (after KYC).
- **How to contribute**: Watch for `Stellar Wave` labeled issues → apply at https://wave.drips.network when a Wave is live.

Once approved, I’ll provide fast PR reviews and onboarding help.

## Quick Start

### Prerequisites
- Rust 1.80+ (`rustup update`)
- Stellar CLI (latest):
  ```bash
  curl -fsSL https://github.com/stellar/stellar-cli/raw/main/install.sh | sh
  export PATH="$HOME/.stellar/bin:$PATH"
  stellar --version   # v25.x.x+

  git clone https://github.com/YOUR_USERNAME/soroban-pausable-token-wrapper.git
cd soroban-pausable-token-wrapper

# Build optimized release
stellar contract build --release
cargo test
stellar keys generate dev-key --network futurenet
# Fund: https://friendbot-futurenet.stellar.org?addr=YOUR_PUBLIC_KEY
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/pausable_token_wrapper.wasm \
  --source dev-key \
  --network futurenet

  stellar contract invoke \
  --id YOUR_WRAPPER_ID \
  --source dev-key \
  --network futurenet \
  -- init --underlying_token YOUR_UNDERLYING_TOKEN_ID --owner YOUR_PUBLIC_KEY
  stellar contract invoke \
  --id YOUR_WRAPPER_ID \
  --source dev-key \
  --network futurenet \
  -- pause
