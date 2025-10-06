# Token Smart Contract

A full-featured ERC-20 style token implementation for ink! smart contracts on Substrate.

## Features

✅ **Core ERC-20 Functionality**
- Token transfers
- Balance tracking
- Total supply management

✅ **Burn Functionality**
- Users can burn their own tokens
- Reduces total supply
- Emits burn events

✅ **Allowances (ERC-20 Standard)**
- `approve()` - Approve spenders to use tokens
- `transfer_from()` - Transfer tokens using allowances
- `allowance()` - Check allowance amounts

✅ **Pausable**
- Owner can pause/unpause the contract
- Prevents transfers when paused
- Emergency control mechanism

✅ **Blacklist**
- Owner can blacklist addresses
- Blacklisted addresses cannot send or receive tokens
- Owner can remove addresses from blacklist

✅ **Batch Operations**
- `batch_transfer()` - Transfer to multiple recipients in one transaction
- Gas-efficient for multiple transfers

## Build

![Build Success](./build-success.png)

```bash
cargo contract build
```

### Build Results
- Original WASM size: **41.4K**
- Optimized size: **23.8K**
- Built in DEBUG mode

## Contract Artifacts

After building, you can find the contract artifacts in:
```
/root/ink/Token/target/ink
```

Files generated:
- `Token.contract` (code + metadata)
- `Token.wasm` (contract's code)
- `Token.json` (contract's metadata)

## Usage

### Deploy
```bash
cargo contract instantiate --constructor new --args <initial_supply>
```

### Main Functions

#### Transfer Tokens
```rust
token.transfer(to: AccountId, value: Balance)
```

#### Burn Tokens
```rust
token.burn(value: Balance)
```

#### Approve Spender
```rust
token.approve(spender: AccountId, value: Balance)
```

#### Transfer From (Using Allowance)
```rust
token.transfer_from(from: AccountId, to: AccountId, value: Balance)
```

#### Pause/Unpause (Owner Only)
```rust
token.pause()
token.unpause()
```

#### Blacklist Management (Owner Only)
```rust
token.blacklist_address(account: AccountId)
token.remove_from_blacklist(account: AccountId)
```

#### Batch Transfer
```rust
token.batch_transfer(recipients: Vec<(AccountId, Balance)>)
```

### Query Functions

- `total_supply()` - Get total token supply
- `balance_of(owner)` - Get balance of an account
- `allowance(owner, spender)` - Get allowance amount
- `is_paused()` - Check if contract is paused
- `is_blacklisted(account)` - Check if address is blacklisted
- `owner()` - Get contract owner

## Security Features

- **Saturating Arithmetic**: All arithmetic operations use `saturating_add` and `saturating_sub` to prevent overflow/underflow
- **Access Control**: Pause and blacklist functions restricted to owner only
- **Checks-Effects-Interactions**: Follows best practices for state changes
- **Comprehensive Tests**: Includes unit tests for all major functionality

## Events

- `Transfer` - Emitted on token transfers
- `Approval` - Emitted on approvals
- `Burn` - Emitted when tokens are burned
- `Paused` / `Unpaused` - Emitted on pause state changes
- `Blacklisted` / `RemovedFromBlacklist` - Emitted on blacklist changes

## Error Handling

The contract uses a custom `Error` enum:
- `InsufficientBalance` - Not enough tokens
- `InsufficientAllowance` - Not enough allowance
- `Paused` - Contract is paused
- `Blacklisted` - Address is blacklisted
- `Unauthorized` - Caller is not authorized

## Testing

Run unit tests:
```bash
cargo test
```

Run end-to-end tests:
```bash
cargo test --features e2e-tests
```

## License

MIT

---

🦀 Built with Rust + ink! v5.1.1
