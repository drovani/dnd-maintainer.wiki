Welcome to the **dnd-maintainer** wiki — the documentation home for a self-hosted D&D 5th Edition campaign management tool.

## What Is This?

dnd-maintainer is a single-page web application for managing your tabletop RPG campaigns. It gives Dungeon Masters a single place to track campaigns, build characters, log sessions, plan encounters, and organize notes — all running locally on your own hardware with no external accounts or cloud dependencies.

The app runs a local Supabase instance (Postgres in Docker) as its backend, meaning your campaign data stays on your machine. There is no hosted service, no login, and no telemetry.

## Who Is It For?

- **Dungeon Masters** who want a structured tool for campaign prep, session logging, and encounter planning
- **Players** who want to use the guided character builder for creating 5e characters
- **Developers** interested in contributing to an open-source React + Supabase project
- **Self-hosters** who prefer running their own tools over using cloud-based alternatives

## Features

### Campaign Management
Create and manage multiple campaigns with status tracking (active, paused, completed, planning). Each campaign scopes all its characters, sessions, encounters, and notes. Campaigns support soft-delete via archiving and per-campaign color themes.

### Character Builder
A 7-step guided wizard walks through character creation:
1. **Basics** — Name, race, class, background, alignment, level, gender
2. **Abilities** — Ability score generation
3. **Skills** — Skill proficiency selection
4. **Proficiencies** — Tool proficiencies and languages
5. **Equipment** — Weapons, armor, and adventuring gear
6. **Spells** — Spell selection and preparation
7. **Backstory** — Character narrative and history

The builder autosaves progress as a draft and supports both PC and NPC creation.

### Session Tracking
Log sessions with summaries, XP awards, and dates. Track loot distribution with item quantities and gold values. Link encounters to specific sessions for a complete record of what happened at the table.

### Encounter Management
Plan encounters with combatant lists and status tracking. Record round numbers and encounter outcomes as they happen.

### DM Notes
A categorized notes organizer with six categories: lore, NPC, location, quest, item, and general. Notes support pinning, tagging, and search/filter for quick retrieval during sessions.

### Data Export
Download one or more campaigns as timestamped SQL backups. Restore or migrate your data at any time.

### Theming
Three color themes (Default/gold, Sylvan/green, Arcane/purple) with light and dark mode. Theme can be set globally or overridden per campaign.

### Internationalization
All user-facing strings are externalized via react-i18next with type-safe translation keys, ready for community localization. Currently ships with English.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TypeScript (strict), React Router v7 |
| Build | Vite 7 |
| Backend | Supabase (local Postgres + Docker) |
| State | TanStack React Query v5 |
| Styling | Tailwind CSS v4, shadcn/ui components |
| Icons | Lucide React |
| i18n | react-i18next |
| Testing | Vitest, Testing Library |

## Wiki Contents

This wiki is organized into the following sections:

- **[[Architecture Decision Records]]** — Documented decisions about technology choices, patterns, and trade-offs made during development
- **[[Architecture Overview]]** — High-level system design, data flow, routing structure, and key patterns
- **[[Development Setup]]** — Getting the project running locally (Supabase, Docker, environment variables)
- **[[Contributing]]** — Guidelines for contributing code, reporting issues, and submitting PRs
- **[[Roadmap]]** — Planned features, known limitations, and longer-term direction

---

*This project is in active development (v0.1.0). See the [repository](https://github.com/drovani/dnd-maintainer) for the latest code and issues.*

**Character system rollout**: Phase 0 (skeleton) and Phase 1 (Human Fighter L1 vertical slice) are complete. Phase 2 (Fighter levels 2–5, Champion subclass, level-up/down flow) is in progress. See the [[Progressive Rollout Plan|Progressive-Rollout-Plan:-Source-→-Grant-→-Resolver]] for details.
