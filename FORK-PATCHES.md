# Fork patches

Local changes to code this fork shares with upstream
([Wishmaster117/mod-multibot-bridge](https://github.com/Wishmaster117/mod-multibot-bridge)).
Each is marked in the source with a `FORK-PATCH(<id>)` comment. After every
`git merge upstream/main`, run `git grep -n 'FORK-PATCH('` and confirm each id
below is still present and applied.

## `spell-history-cooldowns`

**Where:** `src/MultiBotBridge.cpp`, `BotHasSpellCooldown` at the top of the
anonymous namespace, and every bot cooldown check that calls it.

**Upstream:**

```cpp
if (bot->HasSpellCooldown(spellId))
    return "NOT_READY";
```

**Here:**

```cpp
bool BotHasSpellCooldown(Player const* bot, uint32 spellId)
{
    return bot->GetSpellHistory()->HasCooldown(spellId);
}
...
if (BotHasSpellCooldown(bot, spellId))
    return "NOT_READY";
```

**Why:** the Playerbot core (mod-playerbots/azerothcore-wotlk, merged here
2026-12-11) took AzerothCore's SpellHistory rework (AC #28578), which removed
`Player::HasSpellCooldown` and moved cooldowns to `Unit::GetSpellHistory()`.
Upstream still calls the old method, so the module no longer compiles against
that core. `HasCooldown(spellId)` with no item id is the same question: a spell
with only a category cooldown still gets its own entry ending with the
category.

**When to drop:** once upstream ports to SpellHistory. On that merge the
conflict is upstream's call against our helper call; take upstream's and delete
the helper.
