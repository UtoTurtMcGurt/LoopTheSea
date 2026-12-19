# Configuration

LoopTheSea stores its own preferences under the `loopTheSea_*` and `_loopTheSea_*` namespaces. It intentionally does not read or write legacy pLoop preferences.

Start with:

```text
LoopTheSea status
LoopTheSea sim
LoopTheSea preflight
```

Common preferences can also be edited from KoLmafia's relay browser with:

```text
relay_LoopTheSea.ash
```

The relay page only saves preferences. It does not run LoopTheSea or spend
resources. See [preferences-gui.md](preferences-gui.md).

`LoopTheSea sim` is a read-only readiness report. It does not equip, buy, use,
retrieve, consume, adventure, or maximize. Use it for a quick check of required
items, nice-to-have support, and optional miscellany before running the loop.

## Common Preferences

```text
loopTheSea_runInitialGarbo
loopTheSea_initialGarboCommand
loopTheSea_leg1PreFarmGarboCommand
loopTheSea_leg1FarmCommand
loopTheSea_profitTrackingEnabled
loopTheSea_profitTrackingRequired
loopTheSea_profitTrackingRecap
loopTheSea_underTheSeaCommand
loopTheSea_leg1PearlPolicy
loopTheSea_leg1PearlFarmRoute
loopTheSea_allowOrganLockPearlFarming
loopTheSea_leg1PearlBuyMaxPrice
loopTheSea_leg1PearlManualCheckpoint
loopTheSea_leg2PearlMode
loopTheSea_leg2PearlTargetCount
loopTheSea_leg2PearlBuffer
loopTheSea_leg2PreFarmGarboCommand
loopTheSea_leg2FarmCommand
loopTheSea_leg2GarboAfterPearls
loopTheSea_leg2GarboCommand
loopTheSea_allowOverdrunkRollover
loopTheSea_leg2RunFinalNightcap
loopTheSea_leg2PrepareRollover
loopTheSea_leg2UseWetDatesRollover
loopTheSea_leg2OverflowTurnBurnLocation
```

## Farm Steps

Each leg can run `garbo nobarf` and then any farm command before its full Garbo
run. All four settings are blank by default, and blank skips the step.

```text
loopTheSea_leg1PreFarmGarboCommand = garbo nobarf ascend
loopTheSea_leg1FarmCommand = <any KoLmafia command>
loopTheSea_leg2PreFarmGarboCommand = garbo nobarf
loopTheSea_leg2FarmCommand = <any KoLmafia command>
```

- Leg1: breakfast, pre-farm Garbo, farm command, `initialGarboCommand`, then the
  pearl route and ascension prep.
- Leg2: UnderTheSea, consume, pearls, breakfast sweep, `leg2RolloverCommand`,
  pre-farm Garbo, farm command, `leg2GarboCommand`, then late dailies, nightcap
  and rollover prep.

The pre-farm Garbo command must include `nobarf`. The farm command should leave
the turns you want for the full Garbo run. LoopTheSea restores HP before each
step, but the farm command must choose its own gear. In Leg1 the Fishy pipe and
Lutz stay protected, and KoLmafia will not pull items from the closet or storage
while these steps run, unless `loopTheSea_preserveInitialGarboFishy` is false.

If `leg2RolloverCommand` already runs your farm command, clear it when you set
`leg2FarmCommand`; otherwise both run.

### Diet Value

A higher adventure value buys a bigger diet. These settings apply it to one
CONSUME run and leave `valueOfAdventure` alone, so Garbo still sees your normal
value. Both default to 0, which is off.

```text
loopTheSea_leg2ConsumeValue = 10000
loopTheSea_leg1PreFarmConsumeValue = 10000
```

- `leg2ConsumeValue` adds `VALUE <n>` to the Leg2 pre-pearl consume and its
  simulation. It also works with `leg2UseWetDatesRollover`. The nightcap,
  expanded-organ diet and fish sauce comparison keep using `valueOfAdventure`.
- `leg1PreFarmConsumeValue` runs `CONSUME ALL VALUE <n>` once, after breakfast
  and before the pre-farm Garbo. Organ-expanding gear is removed first. Garbo
  then plans only for the organ space that is left, so its own diet choices,
  such as food picked for Meat buffs, are mostly replaced.

Use whole numbers without commas. If `leg2ConsumeCommand` already contains
`VALUE`, leave `leg2ConsumeValue` at 0.

### Running the Steps

`LoopTheSea leg1farm` runs Leg1 through the farm command and stops before the
full Garbo run. `LoopTheSea leg1full` then continues from there. Each step has
its own checkpoint, so a rerun skips finished steps and repeats the one that
stopped.

## Automated Ascension

Automated ascension should be enabled only after preflight passes.

```text
loopTheSea_ascendEnabled
loopTheSea_ascensionType
loopTheSea_pathId
loopTheSea_className
loopTheSea_moonId
loopTheSea_gender
loopTheSea_astralDeli
loopTheSea_astralPet
loopTheSea_permSkills
loopTheSea_permMinimumBankedKarma
loopTheSea_stopAfterAscension
```

The relay preference page shows the numeric moon sign IDs with their KoL names
and benefit summaries. `loopTheSea_astralDeli` buys one Astral Deli item per
Valhalla visit. `loopTheSea_astralPet` is the historical preference name for the
single Astral Pet Store / armory item bought with `buyarmory`.

Run:

```text
LoopTheSea ascend preflight
```

before:

```text
LoopTheSea ascend
```

## Pearl Modes

Leg1 pearl routing is being split into a public-facing acquisition policy and a
separate farming route:

```text
loopTheSea_leg1PearlPolicy
loopTheSea_leg1PearlFarmRoute
loopTheSea_allowOrganLockPearlFarming
loopTheSea_leg1PearlBuyMaxPrice
loopTheSea_leg1PearlManualCheckpoint
```

Public-safe defaults are:

```text
loopTheSea_leg1PearlPolicy = VALUE
loopTheSea_leg1PearlFarmRoute = AUTO
loopTheSea_allowOrganLockPearlFarming = false
```

Leg2 overdrunk rollover is also opt-in. Public-safe defaults do not run the
final nightcap or expanded-organ rollover branch:

```text
loopTheSea_allowOverdrunkRollover = false
loopTheSea_leg2RunFinalNightcap = false
loopTheSea_leg2RunExpandedOrgansRollover = false
```

Players who opt into Leg2 overdrunk rollover should enable
`loopTheSea_allowOverdrunkRollover` and the desired rollover sub-steps. If
expanded organs are enabled, LoopTheSea verifies the Drunkula/organ-lock gear
before drinking the final nightcap so a missing item does not strand the
character overdrunk.

After the nightcap, LoopTheSea consumes the expanded stomach and spleen slots
while reserving one fullness for wet dates. It then measures the final rollover
outfit, restores and verifies the complete organ-lock set, and directly burns
only the profitable overflow at `loopTheSea_leg2OverflowTurnBurnLocation`
(default: `Barf Mountain`) with weapon attacks. Wet dates are eaten only after
that burn, preventing their rollover effect from being consumed by an adventure.

With `loopTheSea_leg2BuyMeatMaidForRollover = true` (the default), an owned or
affordable Meat Maid is installed before that burn, so the burn can spend the
turns it adds. It is bought only if its price is at most 4 times
`valueOfAdventure`. The burn assumes wet dates give 6 adventures right away; they
give 4-6, so the final projection can end up to 2 below the cap.

`LoopTheSea sim` and `LoopTheSea preflight` will advise players to opt into the
advanced organ-lock route when Drunkula's wineglass, Stooper, the organ-lock
gear, and basic Sea support are detected. The advanced route uses:

```text
loopTheSea_leg1PearlPolicy = ALWAYS_FARM
loopTheSea_leg1PearlFarmRoute = ORGAN_LOCK
loopTheSea_allowOrganLockPearlFarming = true
```

The advanced route defaults to a conservative underwater familiar package:

```text
underTheSeaPrep_pearlFamiliar = Grouper Groupie
underTheSeaPrep_pearlFamiliarEquipment = gill rings
```

`Grouper Groupie` is the default because it can adventure underwater without
spending the familiar item slot on breathing support. `gill rings` are a safe
historical default, not a pearl-drop requirement. Advanced users may set a
different familiar or familiar item, including `none`, but the final outfit must
still pass KoLmafia's underwater access checks before turns are spent.

Leg2 pearl behavior is controlled by:

```text
loopTheSea_leg2PearlMode
```

Typical modes:

- `FARM`: farm selected Leg2 pearls.
- `REPORT`: report expected value without farming.
- `NEVER`: skip Leg2 pearl farming.

Operationally, `ORGAN_LOCK` still uses `UnderTheSeaPrep postgarbo`. Non-organ
routes use held or bought pearls, then call `UnderTheSeaPrep finishplain` for
Codpiece mounting, pre-ascension cleanup, ordinary turn burning, and PvP.
`RESERVED_TURNS` is reserved for the future normal-turn pearl farming branch
and will currently stop with a clear message.

## Leg2 Fishy Sources

When Fishy runs out during Leg2 pearl farming, LoopTheSea tries, in order: the
fishy pipe, Lutz's skate-park buff, Seal Clubber BOFA some fish, a Lucky!
Haggling trip, and finally `cuppa Gill tea` (capped by
`loopTheSea_leg2GillTeaMaxPrice`).

The Lucky! Haggling trip takes Lucky! to The Brinier Deepers, whose lucky
noncombat, The Haggling, gives 20 turns of Fishy for one adventure. LoopTheSea
takes the trip on the last Fishy turn when no free source is waiting, so it
costs one adventure instead of two. It skips the trip when the adventures it
costs, priced at `loopTheSea_leg2FishyValueOfAdventure` (or `valueOfAdventure`),
are worth more than the Gill tea it replaces, or when the trip would leave too
few adventures for the projected pearl fights.

```text
loopTheSea_leg2UseLuckyFishy = true
loopTheSea_leg2LuckyFishySources = SAXOPHONE,HEARTSTONE,SCEPTER,CLOVER,PILLKEEPER,HERMIT,MALL
loopTheSea_leg2LuckyFishyCloverMaxPrice = 0
loopTheSea_leg2LuckyFishyMaxTrips = 10
```

Sources are tried in the listed order; remove any you want to keep for other
uses:

- `SAXOPHONE`: an owned Apriling band saxophone, up to 3 plays a day. It is not
  conjured from the helmet.
- `HEARTSTONE`: Heartstone: %luck, once a day, after LUCK is unlocked. The
  Heartstone is swapped into acc2 for the cast and swapped back.
- `SCEPTER`: the August Scepter's Aug. 2nd skill, which uses one of the five
  shared daily casts unless today is the 2nd.
- `CLOVER`: 11-leaf clovers already in inventory (not the closet).
- `PILLKEEPER`: the Eight Days a Week Pill Keeper's free daily use.
- `HERMIT`: up to 3 hermit 11-leaf clovers a day.
- `MALL`: mall 11-leaf clovers, only when
  `loopTheSea_leg2LuckyFishyCloverMaxPrice` is above 0 and the clover plus the
  trip turn costs less than the Gill tea it replaces.

`LoopTheSea status`, `LoopTheSea sim` and the post-run pearl report show how
many refreshes each source can still supply today. The pre-consume fish sauce
top-up is skipped when BOFA and Lucky! refreshes can cover the projected
shortfall.

## Player-Owned Preferences

Some KoLmafia preferences are intentionally not managed by LoopTheSea. For example, `maximizerCombinationLimit` should be set by the player according to their own performance tolerance.
