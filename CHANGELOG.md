# Changelog

## Unreleased

- Initial public alpha repository structure.
- Added LoopTheSea orchestration script.
- Added a relay-browser preference GUI for common LoopTheSea and UnderTheSeaPrep settings.
- Added hard-required gear documentation for the full loop.
- Added UnderTheSeaPrep Leg1 pearl and pre-ascension helper.
- Added Leg2 pearl combat CCS and Seal Clubber BOFA Fishy CCS.
- Added documentation for dependencies, configuration, and recovery.
- Hardened Leg2 Pantogram setup so consume/stat prep runs before pressure-gear probing and diagnostics explain stat-gated pressure gear.
- Reordered Leg2 rollover so expanded organs are consumed before a guarded, attack-only overflow burn, while wet dates remain reserved until all profitable turns are spent.
- Added a Lucky! Haggling Fishy refresh for Leg2 pearl farming (The Brinier Deepers, 20 Fishy per adventure) that runs before the Gill tea fallback, with configurable Lucky! sources.
- Hardened pearl combat detection against stale KoLmafia combat markers and added inexpensive Muscle fallback potions for short Leg1 routes.
- Added optional pre-farm `garbo nobarf` and farm-command steps to each leg, plus `LoopTheSea leg1farm` to stop before the full Garbo run. A nobarf run no longer counts as the full Leg1 Garbo run.
- Added `loopTheSea_leg2ConsumeValue` and the optional Leg1 `loopTheSea_leg1PreFarmConsumeValue` step, which raise the adventure value for one CONSUME run without changing `valueOfAdventure`.
- Fixed rollover projections counting the maid, clock, pagoda, and Borrowed Time twice in both legs.
- Leg2 now installs the Meat Maid before the overflow burn, so its turns are spent instead of lost to the rollover cap.
