# 0G Invariants

The following rules must always be respected when developing on 0G:

- 0G Chain is EVM-compatible, but gas pricing and performance characteristics differ from Ethereum
- Storage writes are asynchronous and not instantly final
- Storage integrity must be verified using returned root hashes
- Large data must be chunked; do not assume single-transaction uploads
- Compute jobs require prepaid balances
- Fine-tuning uses a separate compute account balance
- Do not assume Ethereum mainnet RPC endpoints or chain IDs
