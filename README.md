# Pund

```
!voice enable
!walk straight 5
!turn right 90
!ad 15m global Buying diamonds, dm me
!players
!pos
```

## Commands

| Section | Commands |
| --- | --- |
| move | `walk`, `turn`, `jump`, `sneak`, `sprint`, `stop`, `look`, `lookat`, `rotation`, `facing`, `follow`, `goto`, `tp`, `pos` |
| chat | `say`, `cmd`, `msg`, `reply` |
| ad | `ad <15m\|30s\|1h> <global\|local> <text>`, `ad stop`, `stopad`, `ad list` |
| inv | `inv`, `count`, `equip`, `armor`, `hotbar`, `drop`, `toss`, `use`, `takeoff armor`, `clear` |
| combat | `attack`, `guard`, `eat`, `autoeat` |
| world | `dig`, `mine`, `sleep`, `respawn`, `time`, `health`, `food`, `dimension` |
| players | `players`, `nearby`, `who`, `ping` |
| voice | `voice enable`, `voice disable` |
| music | `music <url>`, `music stop\|next\|pause\|play`, `volume`, `loop`, `shuffle` |
| flow | `wait`, `sleepms`, `echo`, `set`, `loop … end`, `if … endif`, `help` |
| bot | `connect`, `disconnect`, `reconnect`, `stats`, `version` |

## Flow

```
!loop 3
!say tick
!turn right 45
!wait 1
!end

!if voice
!say voice is up
!endif

!set owner Steve
!say $owner is online
```

Conditions: `online`, `offline`, `voice`, `no voice`, `ads`, `no ads`.
