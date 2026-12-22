### 1. Setup Phase
```rust
new_game(player_a, player_b)
```

Both players must authorize the call, so a game can only be opened with
their consent, and `player_a` and `player_b` must be different addresses.
The contract stores a single game slot, so `new_game` only succeeds once the
stored game has reached `Phase::Finished`; it never overwrites a game in
progress. Because there is no timeout on a game, a game that both players
abandon stays in the slot: neither a participant nor anyone else can start a
new one in that deployment until the stored game is finished.
