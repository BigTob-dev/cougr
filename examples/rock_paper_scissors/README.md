```rust
new_match(player_a, player_b, best_of: 3)
```
Creates a best-of-N match. `best_of` must be odd and at least 1 (1, 3, 5, ...);
there is no upper bound, and even or zero values are rejected because
`check_match_winner` needs `best_of / 2 + 1` wins. `player_a` and `player_b`
must be different addresses and both must authorize the call. The contract
stores a single match slot, so `new_match` only succeeds once the stored match
has reached `Phase::Resolved`; it never overwrites a match in progress. Because
a match has no timeout outside the reveal phase, a match that both players
abandon stays in the slot: neither a participant nor anyone else can start a
new one in that deployment until the stored match is resolved.
