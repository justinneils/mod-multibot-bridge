# Fork patches

Local changes to code this fork shares with upstream
([Wishmaster117/mod-multibot-bridge](https://github.com/Wishmaster117/mod-multibot-bridge)).
Each is marked in the source with a `FORK-PATCH(<id>)` comment. After every
`git merge upstream/main`, run `git grep -n 'FORK-PATCH('` and confirm each id
below is still present and applied.

No patches are open.

## Retired

- `spell-history-cooldowns` (2026-12-11 to 2026-12-19): routed bot cooldown
  checks through `GetSpellHistory()->HasCooldown` after the Playerbot core
  removed `Player::HasSpellCooldown`. Dropped when upstream ported the same call
  sites itself in `7eb378d`; upstream passes `ignoreCategoryCooldown = true`,
  which matches the old per-spell check more closely.
