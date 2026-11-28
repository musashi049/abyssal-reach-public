# The campaign and difficulty

*Sectors, relics, seals and the four difficulty levels*  ·  [Back to the guide](../README.md)


**The Abyssal Reach** is ten sectors in three regions. A sector stays hidden until it touches one you've cleared.

```mermaid
flowchart BT
  gate(["The Outer Gate"]) --> drift(["Cinder Drift"])
  gate --> spires{{"Broken Spires"}}
  drift --> hollow{{"The Hollow Choir"}}
  spires --> ember(("Ember Sanctum<br/>The Hollow Gunner · Ember Relic"))
  hollow --> tidegate(["Drowned Lanterns"])
  ember -. "Ember Relic breaks the seal" .-> tidegate
  ember --> veil{{"The Grey Veil"}}
  tidegate --> tide(("Tide Warden's Rest<br/>Warden · Tide Relic"))
  veil --> gale(("Howling Reach<br/>Warden · Gale Relic"))
  tide --> maw[["The Maw<br/>sealed: needs Tide + Gale"]]
  gale --> maw
```

| Sector | Region | Type | Tier | Needs |
|---|---|---|:-:|---|
| The Outer Gate | Ashfall Verge | Skirmish | 1 | the start |
| Cinder Drift | Ashfall Verge | Skirmish | 1 | |
| Broken Spires | Ashfall Verge | Elite hunt | 2 | |
| The Hollow Choir | Ashfall Verge | Elite hunt | 2 | |
| Ember Sanctum | Ashfall Verge | Warden | 2 | |
| Drowned Lanterns | The Pale Expanse | Skirmish | 3 | Ember Relic |
| The Grey Veil | The Pale Expanse | Elite hunt | 3 | |
| Tide Warden's Rest | The Pale Expanse | Warden | 3 | |
| Howling Reach | The Pale Expanse | Warden | 4 | Ember Relic |
| The Maw | Heart of the Void | Final | 5 | Tide and Gale Relics |

| Sector type | What happens |
|---|---|
| **Skirmish** | Survive the onslaught for 40 seconds. |
| **Elite hunt** | 45 seconds of heavier foes: Husk Carriers and Veil Stalkers join from the start. |
| **Warden** | 25 seconds of waves, then the boss that guards a relic. |
| **Final** | 30 seconds of waves, then the First Gunner. |

| Relic | Won at | Power for the whole squad |
|---|---|---|
| **Ember** | Ember Sanctum | +20% damage |
| **Tide** | Tide Warden's Rest | +25% maximum health |
| **Gale** | Howling Reach | +15% speed, and powers recharge 20% faster |

<p align="center">
  <img src="../assets/screens/result.jpg" alt="The result screen after the Hollow Gunner falls: Sector Cleared, the Ember Relic, and the squad score" width="40%">
</p>

---

## ✦ Difficulty

The host can change it between sectors, in the Camp or on the map. It works the same in solo and squad play.

| Level | Enemy health | Enemy damage | Swarm size | Enemy shots | Line | Your health | Score |
|---|:-:|:-:|:-:|---|:-:|:-:|:-:|
| **Pilgrim** | ×0.6 | ×0.5 | ×0.7 | slower, less often | 15 | ×1.3 | ×0.5 |
| **Knight** | ×1 | ×1 | ×1 | normal | 10 | ×1 | ×1 |
| **Hunter** | ×1.35 | ×1.4 | ×1.25 | faster, more often | 8 | ×1 | ×1.5 |
| **Abyssal** | ×1.8 | ×1.9 | ×1.5 | fastest, most often | 6 | ×0.85 | ×2 |

Bigger squads face more: every extra pilot adds 50% to enemy health and 70% to a Warden's, and the swarm arrives faster. A lone pilot faces a shorter final boss.
