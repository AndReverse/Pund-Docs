# Pund

Pund is the scripting language of MusicVoice — a Minecraft bot and music engine.

Documentation: https://andreverse.github.io/Pund-Docs/

## Quick start

Every command starts with `!`. Lines without `!` are comments.

```
!voice enable
!walk straight 5
!turn right 90
!ad 15m global Buying diamonds, dm me
!players
!pos
```

## Sections

- move — walk, turn, jump, sneak, sprint, look, follow, goto, tp, pos
- chat — say, cmd, msg, reply
- ad — periodic adverts (`!ad 15m global text`), `!stopad`
- inv — inventory, equip, drop, toss, use, takeoff armor, clear
- combat — attack, guard, eat, autoeat
- world — dig, mine, sleep, respawn, time, health, food, dimension
- players — players, nearby, who, ping
- voice & music — voice, music, volume, loop, shuffle
- flow — wait, sleepms, echo, set, loop, if, help
- bot — connect, disconnect, reconnect, stats, version

Full reference: [index.html](index.html) or [Pund.html](Pund.html).
