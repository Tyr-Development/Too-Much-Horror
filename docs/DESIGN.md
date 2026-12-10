# Design framework

## Purpose

Too Much Horror is a horror-first pack; its working design premise is **survive the incomprehensible**. Horror is the primary experience, not merely a cosmetic overlay on an otherwise ordinary magic or technology pack. Discovery, uncertainty, tension, adaptation and consequences are promising design axes, not yet an approved progression system.

## Product boundaries

- TMH owns the pack experience: mod selection and integration, configuration, balance, pack-specific data, progression and testing.
- Tyr-Horror owns reusable scary encounters and supernatural horror systems; Stalker and Liminal remain independently installable.
- Creatures of the Night owns the living ecosystem, factions and strategic world interactions, rather than being a collection of scare mechanics.
- Dreadlands is a separate product with its own endgame dimension/boss design for Too Much Magic; it is not automatically part of TMH.
- Tyr-Full-Stack is a separate coding target; the NEEPMeat-inspired investigation belongs there. TMH can evaluate a future compatible artifact without committing to a port, fork or dependency.
- Tyr-Library supplies neutral reusable mechanisms when needed; do not duplicate existing product capabilities.

No upstream project is a required runtime dependency of TMH yet. Coordinate feature requirements downstream-to-upstream, implementation upstream-to-downstream, and verify exact released artifacts before pack adoption.

## Open design directions

- Horror could shift from being prey to adapting or mastering the environment; a biomechanical industrial-horror route is an exploratory proposal.
- Prefer evaluating encounters for tension, meaningful counterplay, pacing, multiplayer behavior, world/save safety, accessibility and repetition fatigue. These are proposed evaluation criteria, not finalized mechanics.
- Determine the actual breadth of horror subgenres, progression structure, world rules and player experience with the owner before committing to implementation.
- Platform selection should follow actual compatible horror prospects and first-party dependencies rather than defaulting to a sibling's stack.

See [decisions](DECISIONS.md) for binding boundaries and unresolved choices. No mechanic, mod or platform is approved merely by appearing here.
