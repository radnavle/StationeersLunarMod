# Stationeers Lunar Mod — "Lunar Nightmare"

A suite of [Stationeers](https://store.steampowered.com/app/544550/Stationeers/) mods that turns the Moon into a
**logistics-and-maintenance game** modelled on NASA's planned south-pole Moon Base.

You don't mine your way out of problems. You have what the last lander brought, and you make it last:
dust wears everything down, gloves make every task clumsy, tools and spares run out, and every fault has a running cost.

> **Status:** concept / pre-alpha. No playable code yet. Project page: <https://radnavle.github.io/StationeersLunarMod/>

## Design pillars

- **Scarcity, not extraction.** No mining except regolith (berms, shielding, landing pads). Everything else arrives on cargo manifests.
- **Dust drives everything.** Landings and airlock cycles spread dust; dust wears seals, panels, filters and tools.
- **Inspect → work order → repair → re-inspect.** Placed parts carry a hidden quality value. Inspection reveals it and writes a work order (actions, parts, workload, accuracy needed). A tired crew below that accuracy makes things worse.
- **Crew are bodies, not inventories.** Mass and bulk limit carrying; dexterity and stamina drop with work and recover with rest; fitness and mood drift slowly; minor injuries happen when plans are sloppy.
- **Every chore is a trade-off.** Power vs. crew time vs. spares, automatable with IC10 at a cost. Otherwise it's just tedium.
- **Sourced numbers.** Every constant in the parameter table cites where it came from, or says plainly that it's a design guess.

## Core loop

```
Resupply landing ──cargo + dust──▶ Plume blasts dust over the base
       ▲                                        │
       │                                        ▼
Spares used up; next manifest          Dust on panels, seals, into airlocks
trades them against food and kits               │
       ▲                                        ▼
Inspect → work order → repair  ◀──needs repair── Wear: leaks, weaker panels, clogged filters
```

Regolith landing pads cut plume damage: the big early investment that breaks the loop.

## Mod suite

All feature mods depend only on **Lunar Core**, never on each other, so they don't fight over the same patches.

| Mod | What it adds |
|---|---|
| **Preset** (XML) | "Lunar Nightmare" difficulty: no mining, adjusted recipes |
| **Lunar Core** | Shared dust field, wear API, item mass & bulk, time scaling, seeded randomness, sourced parameter table, multiplayer sync |
| Dust | Deposition, airlock ingress, cleaning stations, electrodynamic dust shields |
| Cleaning | Coverage-based cleaning that spends power, filters and brush heads |
| Operations & outcomes | Tool use → seeded outcome → inspection → wear |
| Wear & repair | Dust-driven wear; each repair needs its own tool and spare part |
| Tool logistics | Tool kits at airlocks; levers, pulleys and tool heads wear out |
| Crew health & EVA | Stamina, dexterity, fitness, mood; exercise, leisure, clumsy gloves |
| Body | Hands, back, lungs, eyes, dizziness; fixed by rest, eye wash, meds |
| Time | Crew day ≈ 2 h real time; lunar light cycle on its own clock |
| Logistics | Cargo manifests, resupply landings, prefab kits |
| Construction | Rigging plans to move, mount and unmount; hidden placement quality |
| Regolith | Scooping, berms, shielding, landing pads |
| Life support & food | Filters, scrubbers, water loop, shipped food + crops |
| Power & light cycle | Solar, batteries through the dark |
| Mobility & transport | Carts and trolley hoists on paths, rovers; robots reuse the paths |
| Robots (later) | LArRE overhaul: off rails, on player-drawn paths, running mission programs |
| Radiation (later) | Solar particle events, shelter, shielding |

## Missions & roles

- **Assembly** — prepare the site and build from parts; regolith caves can collapse, placement errors need rework.
- **Maintenance** — many worn parts; the order of repairs matters.
- **Survival** — random but survivable faults (airlock, EVA emergency, landing crash, missed delivery). A fault only fires if a recovery path exists with what's on base.
- **Mission control** — one player writes procedures (as programs) and the crew schedule: work, rest, exercise. Crew players carry them out; robots run the same programs for absent players.

## Build order

0. **XML preset** — no mining, recipes, difficulty. A weekend; teaches the build-and-publish pipeline.
1. **Airlock vertical slice** *(first real milestone)* — one airlock, one door seal, the whole loop:
   dust ingress → hidden seal wear → inspection → work order → repair with 2–3 tools (seeded outcome, dexterity-dependent) → re-inspection → leak with a running cost if ignored.
   Tests the biggest technical risks (patching wear/airlocks, syncing hidden state, save/load, seeded randomness) and the biggest design risk (is maintenance fun?). The Core is extracted from what this slice actually needs.
   **Success criterion:** in a playtest, players inspect without being told to and argue about "fix now vs. rest first."
2. **Transport slice** — mass and bulk for ~20 construction items, one cart on a path, one trolley hoist; reuses dexterity and stamina from slice 1.
3. Logistics: manifests, resupply, prefab kits.
4. Landings, plumes, regolith pads.
5. Food, power through the dark, construction, mobility, radiation.
6. LArRE overhaul: path robots running mission programs.

## Open questions

| Question | Current guess |
|---|---|
| Equator-style light cycle (≈14 days light / 14 dark) or south pole (sun skims the horizon, long light on ridges, craters in permanent shadow)? | South pole, to match NASA's Moon Base |
| Depend on third-party mods (vehicles, server racks) or build our own? | Only StationeersLaunchPad; talk to authors before depending on theirs |
| How much food is grown vs. shipped? | Shipped baseline; crops as supplement and for morale |
| Does the existing wear mechanic cover structures and devices? | Partly; the Wear mod extends it to everything dust touches |
| Who carries out manifests: players or robots? | Players by choice; robots run the same programs for absent players |
| How are faults kept survivable? | Hand-written fault cards with requirements first |

## Technical notes

- Code mods are C# DLLs loaded through **BepInEx + StationeersLaunchPad**; the preset is a plain XML mod.
- Physics in Stationeers runs in real seconds. With a 2 h crew day, crew time runs ~12× faster than the simulation, so **all rates live in crew-time units in the Core** and are converted there.
- Randomness is seeded, decided on the server and logged, so multiplayer stays in sync and failed repairs can be replayed.
- A Python reference model (`reference-model/`) is the source of truth for rates; the C# port is regression-tested against it.

## Repository layout

```
docs/               Project page (GitHub Pages)
preset/             XML-only "Lunar Nightmare" preset
core/               Lunar Core library (C#)
slices/airlock/     First vertical slice
reference-model/    Python reference model + parameter table with sources
```

## Rough effort

≈ 90–150 AI-assisted person-days for a minimum version (preset, Core, time, dust, outcomes and inspection, ~5 tools, one Maintenance mission);
≈ 280–530 for the full suite. Code is about half the work; playtesting, reverse-engineering, multiplayer debugging, assets and balancing are the rest.

## Inspiration

NASA's Moon Base Student Challenge (2026–27) and the agency's south-pole Moon Base plans; NASA's Electrodynamic Dust Shield demonstration on Blue Ghost Mission 1.
This is an independent fan project, not affiliated with NASA or RocketWerkz.
