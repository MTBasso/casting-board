# The Casting Board

A Pokémon League roguelike. You play as a trainer challenging gyms directly —
a bounded season of escalating Antes (gym tiers), coach-call battles where you
decide when to switch, and a build-crafting shop between fights. See
[REDESIGN.md](REDESIGN.md) for the full design.

> **Live: https://mtbasso.github.io/casting-board/**
>
> An unofficial fan project. It is not affiliated with or endorsed by Nintendo, Game Freak
> or The Pokémon Company. Pokémon names, sprites and data belong to their owners; the MIT
> license covers only the code in this repository.

```sh
npm install
npm run dev        # http://localhost:5173
npm test           # sim + engine test suite
npm run typecheck  # tsc --noEmit, strict
npm run build      # static PWA build into dist/
npx tsx scripts/fetch-dex.ts   # regenerate species data + sprites (rarely)
```

Pushing to `main` builds, tests, and deploys to GitHub Pages automatically
(`.github/workflows/deploy.yml`).

<p>
  <img src="docs/screenshots/draft.png" width="32%" alt="Choosing a starter">
  <img src="docs/screenshots/battle.png" width="32%" alt="A coach-call battle">
  <img src="docs/screenshots/shop.png" width="32%" alt="The between-Ante shop">
</p>

## The one architectural rule

**`src/sim` is pure.** Nothing inside it imports React, touches the DOM, reads a
clock, or calls `Math.random`. State goes in, state comes out.

Hold that line and three things stay free:

- **Saves** are `JSON.stringify` on the run/career state
- **Offline catch-up and balance testing** are just calling the same functions
  in a loop, headless
- **The UI is replaceable** without touching the game

## Layout

```
src/
  sim/
    types.ts       Domain types shared across the sim (TypeId, RngState, ...)
    rng.ts         Seeded mulberry32 — the seed lives in state
    season/        The game itself — one season/Ante run engine
      types.ts       RunState, LeagueCharter, Rarity, Doctrine
      engine.ts      createRun, startRun, applyAnteResult — the run's lifecycle
      battle.ts      1-on-1 coach-call battles: switching, turn resolution
      draft.ts       The opening starter draft
      growth.ts      Mid-run roster growth: wild catches, eggs, trades, evolution
      doctrines.ts   The between-Ante shop
      career.ts      Cross-season meta-progression: Mentors, the Pokédex log
      sacrifice.ts   The extra-life archetype
      gym.ts         Gym party sizing/scaling per Ante
      roster.ts      The curated species pool, rarity-tiered
  data/           The swappable creature layer
    catalog.ts      Species lookups behind a CreatureCatalog interface
    species.dex.ts  Generated dex data (Gen 1-5)
    roster.ts       The curated 223-species roster slugs
    typechart.ts    Type effectiveness + threat scoring
  persist/
    seasonSave.ts   IndexedDB-backed Career persistence (Mentors, Pokédex)
  ui/
    season/         React. Reads the sim, never simulates. One screen per
                     RunStatus/growth phase (Draft, Ante, Shop, Trade, Egg,
                     Evolve, Reprieve, End) plus the Pokédex overlay.
scripts/
  fetch-dex.ts        Regenerates species data and sprites
  switch-probe.ts     Redesign probe: does switch-only coach-calling hold up?
  evolution-probe.ts  Redesign probe: do evolution lines finish in a season?
  analysis.ts         Ad-hoc design analysis over the type chart
```

## Determinism

The RNG seed lives in `RunState`, so a run resumes the exact stream it left and
two runs from the same seed produce byte-identical outcomes. That is what makes
the redesign probes (`scripts/switch-probe.ts`, `scripts/evolution-probe.ts`)
trustworthy.

## How this was built

The game was designed and built in written steps. Each step left a file in the repo, so you can
trace a feature from the idea to the shipped code. I used AI coding agents for much of the
implementation, working from those documents.

1. **Decide.** [`REDESIGN.md`](REDESIGN.md) is the living design: a table of settled decisions,
   each with a "why", and a list of what's still open. The redesign replaced the earlier
   league-manager concept, because the old design's biggest risk was that battles were never
   visible.
2. **Probe before building.** Before committing to a mechanic, a small script answers the design
   question: [`scripts/switch-probe.ts`](scripts/switch-probe.ts) asks whether switch-only
   coach-calling holds up, and [`scripts/evolution-probe.ts`](scripts/evolution-probe.ts) asks
   whether evolution lines finish within a season. They only work because the simulation is
   pure and seeded (see above).
3. **Plan.** [`docs/plans/`](docs/plans) holds one plan per feature, broken into steps and
   marked done as each merges.
4. **Review.** [`docs/reviews/`](docs/reviews) holds critiques of the code and design against the
   repo's own rules (for example "`src/sim` stays pure"). Each finding comes with options, and
   the picks are recorded in the plan.
5. **Implement on a branch, with tests.** Features land through feature branches and merges.
   The simulation has [a Vitest suite](src/sim/season) covering the engine, draft, battles,
   doctrines, growth, career and sacrifice rules.
6. **Ship.** Every push to `main` runs the tests, the strict type check and the build, then
   deploys to GitHub Pages
   ([`deploy.yml`](.github/workflows/deploy.yml)).

## License

MIT, see [LICENSE](LICENSE). That covers the code only; see the note at the top.
