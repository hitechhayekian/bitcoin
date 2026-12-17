Wallet
------

- The `sendmany`, `send`, `fundrawtransaction` and `walletcreatefundedpsbt`
  RPCs now respect the wallet's `avoid_reuse` flag when selecting inputs
  automatically, as `sendtoaddress` already did. On a wallet with the flag
  enabled, these RPCs no longer spend outputs received at addresses that
  have already been spent from, and may now fail with "Insufficient funds"
  where they previously succeeded by selecting such outputs. (#37259)
