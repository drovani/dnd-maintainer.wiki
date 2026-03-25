## Context

The D&D 5e character sheet has a fundamental problem: races, classes, backgrounds, feats, and items all contribute to many different parts of the character sheet (ability scores, proficiencies, features, HP, speed, spellcasting, etc.), but the current codebase represents these as flat data structures with ad-hoc merge logic. This makes it impossible to:

- Answer "where did this bonus come from?" (provenance)
- Model player choices within a source (Half-Elf's +1 to two chosen abilities)
- Implement level-up/level-down (Issue #44) — there's no concept of "what does level 3 Fighter grant?"
- Add new contributor types (feats, magic items) without touching every consumer

This document defines the **Source → Grant → Resolver** architecture: a plugin-like system where each source declares typed grants, and a pure-function resolver merges them into a computed character sheet.

---

## Terminology

| Term | Definition |
|------|-----------|
| **Source** | Anything that contributes to the character sheet: a race, a class level, a background, a feat, or a magic item. |
| **Grant** | A single typed effect a Source provides: +2 STR, proficiency in longswords, Darkvision feature, etc. |
| **GrantBundle** | A Source's collection of Grants, tagged with where they came from (provenance). |
| **Resolver** | A pure function that takes all applicable GrantBundles + stored player choices → produces a fully computed `ResolvedCharacter`. |
| **Choice** | A player decision required by a Grant (e.g., "pick 2 skills from this list"). Stored persistently. |
| **PendingChoice** | A Choice-type Grant that has no stored decision yet. Drives the builder UI. |
| **CharacterBuild** | The persisted data: which sources are active, base ability scores, and all stored choices. This is the single source of truth. |
| **ResolvedCharacter** | The computed output: final ability scores, proficiencies, features, HP, etc. Never stored — always derived. |

---

## Layer Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         UI Layer                                │
│  Character Builder (steps)  │  Character Sheet (display/edit)   │
│         ▲ reads ResolvedCharacter    ▲ reads ResolvedCharacter  │
│         │ dispatches Choices         │                          │
└─────────┼────────────────────────────┼──────────────────────────┘
          │                            │
┌─────────┴────────────────────────────┴──────────────────────────┐
│                    useResolvedCharacter Hook                     │
│  useMemo(() => resolveCharacter(input))                         │
│  - Collects GrantBundles from active Sources                    │
│  - Passes bundles + choices to Resolver                         │
│  - Returns ResolvedCharacter + PendingChoices                   │
└─────────┬────────────────────────────┬──────────────────────────┘
          │                            │
    ┌─────┴──────┐              ┌──────┴───────┐
    │  Resolver   │              │ Source Lookup │
    │  (pure fn)  │◄─────────── │ collectBundles│
    │  No I/O     │  bundles    │ getRaceSource │
    │  No state   │             │ getClassSource│
    └─────┬──────┘              └──────┬───────┘
          │                            │
          │ reads                       │ reads
          ▼                            ▼
┌──────────────────┐        ┌──────────────────────┐
│ CharacterBuild   │        │ Static Source Data    │
│ (DB: JSONB col)  │        │ (TypeScript files)    │
│ - raceId         │        │ - races.ts            │
│ - appliedLevels  │        │ - classes.ts          │
│ - choices        │        │ - backgrounds.ts      │
│ - baseAbilities  │        │ - feats.ts            │
│ - feats          │        │ - items.ts            │
└──────────────────┘        └──────────────────────┘
```

---

## 1. Grant Type System

Grants are a **discriminated union** on `type`. Each variant carries exactly the data the resolver needs to merge it.

### File: `src/types/grants.ts`

```typescript
// --- Damage types (new) ---
export const DAMAGE_TYPES = [
  'acid', 'bludgeoning', 'cold', 'fire', 'force', 'lightning',
  'necrotic', 'poison', 'psychic', 'radiant', 'thunder',
] as const
export type DamageTypeId = (typeof DAMAGE_TYPES)[number]

// --- Feature definition (replaces old flat Feature interface) ---
export interface FeatureDef {
  /** Stable ID, e.g. 'darkvision', 'rage', 'sneak-attack' */
  readonly id: string
  /** i18n: gamedata:features.${id}.name / .description */
  readonly usesPerRest?: 'short' | 'long'
  readonly usesCount?: number
}

// --- Grant variants ---

export interface AbilityBonusGrant {
  readonly type: 'ability-bonus'
  readonly ability: AbilityKey
  readonly value: number
}

export interface AbilityChoiceGrant {
  readonly type: 'ability-choice'
  readonly count: number          // how many abilities to pick
  readonly value: number          // bonus per chosen ability
  readonly from: readonly AbilityKey[] | null  // null = any
  readonly excludeFixed: boolean  // exclude abilities with fixed bonus from same source
}

export interface ProficiencyGrant {
  readonly type: 'proficiency'
  readonly category: 'armor' | 'weapon' | 'tool' | 'saving-throw' | 'language'
  readonly ids: readonly string[] // typed per category at usage site
}

export interface ProficiencyChoiceGrant {
  readonly type: 'proficiency-choice'
  readonly category: 'skill' | 'tool' | 'language'
  readonly count: number
  readonly from: readonly string[] | null  // null = all in category
}

export interface SkillExpertiseGrant {
  readonly type: 'skill-expertise'
  readonly count: number
  readonly from: readonly SkillId[] | null  // null = any proficient skill
}

export interface FeatureGrant {
  readonly type: 'feature'
  readonly feature: FeatureDef
}

export interface SpeedGrant {
  readonly type: 'speed'
  readonly mode: 'walk' | 'swim' | 'fly' | 'climb' | 'burrow'
  readonly value: number
}

export interface SizeGrant {
  readonly type: 'size'
  readonly size: SizeId
}

export interface HitDieGrant {
  readonly type: 'hit-die'
  readonly die: 6 | 8 | 10 | 12
}

export interface HpBonusGrant {
  readonly type: 'hp-bonus'
  readonly perLevel: number  // e.g., Dwarven Toughness = 1
}

export interface ResistanceGrant {
  readonly type: 'resistance'
  readonly damageType: DamageTypeId
  readonly level: 'resistance' | 'immunity'
}

export interface SpellcastingGrant {
  readonly type: 'spellcasting'
  readonly ability: AbilityKey
  readonly progression: 1 | 0.5 | 0.333  // full/half/third caster
  readonly pactMagic: boolean             // warlock uses different slot math
}

export interface SpellGrant {
  readonly type: 'spell'
  readonly spellId: string
  readonly spellLevel: number
  readonly mode: 'always-known' | 'cantrip' | 'counts-against-known'
}

export interface AsiGrant {
  readonly type: 'asi'
  readonly points: number  // standard = 2
}

export interface SubclassGrant {
  readonly type: 'subclass'
}

export interface EquipmentGrant {
  readonly type: 'equipment'
  readonly items: readonly { readonly itemId: string; readonly quantity: number }[]
}

export interface EquipmentChoiceGrant {
  readonly type: 'equipment-choice'
  readonly options: readonly (readonly { readonly itemId: string; readonly quantity: number }[])[]
}

export type Grant =
  | AbilityBonusGrant | AbilityChoiceGrant
  | ProficiencyGrant  | ProficiencyChoiceGrant | SkillExpertiseGrant
  | FeatureGrant      | SpeedGrant             | SizeGrant
  | HitDieGrant       | HpBonusGrant           | ResistanceGrant
  | SpellcastingGrant  | SpellGrant             | AsiGrant
  | SubclassGrant      | EquipmentGrant         | EquipmentChoiceGrant
```

### How the union handles edge cases

| D&D Rule | Grant representation |
|----------|---------------------|
| Half-Elf: +2 CHA, +1 to two others | `AbilityBonusGrant(cha, 2)` + `AbilityChoiceGrant(count: 2, value: 1, from: null, excludeFixed: true)` |
| Rogue: 4 skill proficiencies | `ProficiencyChoiceGrant(category: 'skill', count: 4, from: [...rogue skills])` |
| Bard: any 3 skills | `ProficiencyChoiceGrant(category: 'skill', count: 3, from: null)` |
| Fighter extra ASIs (levels 6,8,12,14,16,19) | `AsiGrant(points: 2)` in those levels' grant arrays |
| Dwarven Toughness (+1 HP/level) | `HpBonusGrant(perLevel: 1)` |
| Tiefling: fire resistance | `ResistanceGrant(damageType: 'fire', level: 'resistance')` |

---

## 2. Source Definitions

### File: `src/types/sources.ts`

```typescript
// --- Provenance tag: identifies where a grant came from ---
export type SourceTag =
  | { readonly origin: 'race'; readonly id: RaceId }
  | { readonly origin: 'class'; readonly id: ClassId; readonly level: number }
  | { readonly origin: 'background'; readonly id: BackgroundId }
  | { readonly origin: 'feat'; readonly id: string }
  | { readonly origin: 'item'; readonly id: string }

// --- A tagged bundle of grants ---
export interface GrantBundle {
  readonly source: SourceTag
  readonly grants: readonly Grant[]
}

// --- Source shape per origin type ---

export interface RaceSource {
  readonly id: RaceId
  readonly grants: readonly Grant[]
}

export interface LevelUp {
  readonly grants: readonly Grant[]
}

export interface ClassSource {
  readonly id: ClassId
  readonly primaryAbility: AbilityKey
  readonly levels: readonly LevelUp[]  // index 0 = level 1, index 19 = level 20
}

export interface BackgroundSource {
  readonly id: BackgroundId
  readonly grants: readonly Grant[]
}

export interface FeatSource {
  readonly id: string
  readonly prerequisites?: readonly FeatPrerequisite[]
  readonly grants: readonly Grant[]
}

export interface ItemSource {
  readonly id: string
  readonly grants: readonly Grant[]
  readonly requiresAttunement: boolean
}
```

### Example: Dwarf (Hill) as a RaceSource

```typescript
// src/lib/sources/races.ts
export const RACE_SOURCES: readonly RaceSource[] = [
  {
    id: 'dwarf-hill',
    grants: [
      { type: 'ability-bonus', ability: 'con', value: 2 },
      { type: 'ability-bonus', ability: 'wis', value: 1 },
      { type: 'speed', mode: 'walk', value: 25 },
      { type: 'size', size: 'medium' },
      { type: 'proficiency', category: 'language', ids: ['common', 'dwarvish'] },
      { type: 'hp-bonus', perLevel: 1 },
      { type: 'feature', feature: { id: 'darkvision' } },
      { type: 'feature', feature: { id: 'dwarven-resilience' } },
      { type: 'resistance', damageType: 'poison', level: 'resistance' },
    ],
  },
  // ... other races
]
```

### Example: Fighter as a ClassSource (abbreviated)

```typescript
// src/lib/sources/classes.ts
export const CLASS_SOURCES: readonly ClassSource[] = [
  {
    id: 'fighter',
    primaryAbility: 'str',
    levels: [
      // Level 1
      { grants: [
        { type: 'hit-die', die: 10 },
        { type: 'proficiency', category: 'armor', ids: ['light', 'medium', 'heavy', 'shields'] },
        { type: 'proficiency', category: 'weapon', ids: ['simple', 'martial'] },
        { type: 'proficiency', category: 'saving-throw', ids: ['str', 'con'] },
        { type: 'proficiency-choice', category: 'skill', count: 2,
          from: ['acrobatics', 'animalhandling', 'athletics', 'history',
                 'insight', 'intimidation', 'perception', 'survival'] },
        { type: 'feature', feature: { id: 'fighting-style' } },
        { type: 'feature', feature: { id: 'second-wind', usesPerRest: 'short', usesCount: 1 } },
      ]},
      // Level 2
      { grants: [
        { type: 'feature', feature: { id: 'action-surge', usesPerRest: 'short', usesCount: 1 } },
      ]},
      // Level 3
      { grants: [
        { type: 'subclass' },  // martial archetype selection
      ]},
      // Level 4
      { grants: [
        { type: 'asi', points: 2 },
      ]},
      // Level 5
      { grants: [
        { type: 'feature', feature: { id: 'extra-attack' } },
      ]},
      // Level 6
      { grants: [
        { type: 'asi', points: 2 },  // Fighter gets extra ASIs
      ]},
      // ... levels 7-20
    ],
  },
]
```

---

## 3. Persisted Data: CharacterBuild

The `CharacterBuild` is the **single source of truth** stored in the database. It replaces the scattered ability/skill/proficiency/feature columns.

### File: `src/types/choices.ts`

```typescript
// --- Choice key: stable identifier for a specific grant that needs a decision ---
// Format: "{origin}:{id}:{level}:{grantIndex}"
// e.g., "race:halfelf:0:1" = second grant from half-elf race
//        "class:fighter:4:0" = first grant from fighter level 4 (ASI)
export type ChoiceKey = string

export function makeChoiceKey(
  origin: string, id: string, level: number, grantIndex: number
): ChoiceKey {
  return `${origin}:${id}:${level}:${grantIndex}`
}

// --- Decision types (what the player chose) ---
export type ChoiceDecision =
  | { readonly type: 'ability-choice'; readonly abilities: readonly AbilityKey[] }
  | { readonly type: 'skill-choice'; readonly skills: readonly SkillId[] }
  | { readonly type: 'tool-choice'; readonly tools: readonly ToolProficiencyId[] }
  | { readonly type: 'language-choice'; readonly languages: readonly LanguageId[] }
  | { readonly type: 'expertise-choice'; readonly skills: readonly SkillId[] }
  | { readonly type: 'asi'; readonly allocation: Partial<Record<AbilityKey, number>> }
  | { readonly type: 'subclass'; readonly subclassId: string }
  | { readonly type: 'equipment-choice'; readonly optionIndex: number }

// --- Level tracking ---
export interface AppliedLevel {
  readonly classId: ClassId
  readonly classLevel: number  // 1-indexed within this class
}

// --- The persisted character build ---
export interface CharacterBuild {
  readonly raceId: RaceId
  readonly backgroundId: BackgroundId
  readonly baseAbilities: AbilityScores
  readonly abilityMethod: 'standard-array' | 'point-buy' | 'rolling'
  readonly appliedLevels: readonly AppliedLevel[]
  readonly choices: Readonly<Record<ChoiceKey, ChoiceDecision>>
  readonly feats: readonly string[]
  readonly activeItems: readonly string[]
}
```

### Level-up and level-down

```
Level-up:
  1. Push { classId: 'fighter', classLevel: 5 } to appliedLevels
  2. Resolver runs → may produce new PendingChoices (e.g., ASI at level 4)
  3. UI prompts player for pending choices
  4. Choices stored in build.choices under the appropriate ChoiceKey
  5. Resolver re-runs → PendingChoices resolved → sheet updated

Level-down (undo):
  1. Pop last entry from appliedLevels
  2. Remove any choices whose key matches that level
  3. Resolver re-runs → produces correct lower-level sheet

Multiclass (future):
  appliedLevels can interleave classes:
  [
    { classId: 'fighter', classLevel: 1 },  // character level 1
    { classId: 'fighter', classLevel: 2 },  // character level 2
    { classId: 'rogue',   classLevel: 1 },  // character level 3 (multiclass)
  ]
  Character level = appliedLevels.length
  Class level = count entries for that classId
```

### DB storage

New nullable JSONB column on `characters` table:
```sql
ALTER TABLE characters ADD COLUMN build jsonb;
```

The `build` column holds a `CharacterBuild`. Existing characters without a `build` value continue to work with the old columns until migrated.

### What moves OUT of the Character type (eventually)

These fields become **computed by the resolver** and no longer need DB columns:
- `hit_points_max`, `armor_class`, `initiative_bonus`, `proficiency_bonus` (derived from level/abilities)
- `saving_throws`, `skills`, `proficiencies`, `features` (derived from sources + choices)
- `spells` (derived from class source + level)
- `abilities` (base scores live in `build.baseAbilities`; bonuses are grants)

These stay on Character (not derivable):
- `name`, `player_name`, `character_type`, `gender`, `portrait_url`
- `race`, `class`, `level` (denormalized from build for list views/sorting — kept in sync)
- `hit_points_current`, `hit_points_temp` (mutable game state, not derived)
- `personality_traits`, `ideals`, `bonds`, `flaws`, `appearance`, `backstory`, `notes`
- `equipment` (owned items with quantities — distinct from equipment grants)
- `status`, `is_active`

---

## 4. Resolver

The resolver is a **pure, synchronous function**. No I/O, no React, no hooks. Takes input → returns output.

### File: `src/lib/resolver/index.ts`

```typescript
export interface ResolverInput {
  readonly baseAbilities: AbilityScores
  readonly level: number  // = appliedLevels.length
  readonly bundles: readonly GrantBundle[]
  readonly choices: Readonly<Record<ChoiceKey, ChoiceDecision>>
}

export function resolveCharacter(input: ResolverInput): ResolvedCharacter
```

### Processing phases

```
Phase 1: Flatten
  Collect all grants from all bundles into TaggedGrant[] = { grant, source, grantIndex }[]

Phase 2: Resolve by type (each has its own merge strategy)
  ┌────────────────────┬───────────────────────────────────────────┐
  │ Grant type         │ Merge strategy                            │
  ├────────────────────┼───────────────────────────────────────────┤
  │ ability-bonus      │ Sum per ability. Multiple sources stack.  │
  │ ability-choice     │ Lookup choice → apply as bonus, or emit   │
  │                    │ PendingChoice.                            │
  │ proficiency        │ Set union per category. Dedup.            │
  │ proficiency-choice │ Lookup choice → merge into set, or emit   │
  │                    │ PendingChoice.                            │
  │ skill-expertise    │ Lookup choice → flag skills, or emit      │
  │                    │ PendingChoice.                            │
  │ feature            │ Append (features never conflict).         │
  │ speed              │ Per mode: take highest value.             │
  │ size               │ Last wins (single race = single source).  │
  │ hit-die            │ Last wins per class.                      │
  │ hp-bonus           │ Sum all perLevel values.                  │
  │ resistance         │ Dedup per damage type.                    │
  │ spellcasting       │ One setup per class.                      │
  │ spell              │ Append to cantrip/known/always-prepared.  │
  │ asi                │ Lookup choice → apply as ability bonus,   │
  │                    │ or emit PendingChoice.                    │
  │ subclass           │ Lookup choice → load subclass grants,     │
  │                    │ or emit PendingChoice.                    │
  │ equipment          │ Collect into list.                        │
  │ equipment-choice   │ Lookup choice, or emit PendingChoice.     │
  └────────────────────┴───────────────────────────────────────────┘

Phase 3: Derive computed values
  ability.total     = base + sum(bonuses), capped at 20
  ability.modifier  = floor((total - 10) / 2)
  proficiencyBonus  = getProficiencyBonus(level)
  skill.bonus       = abilityMod + (proficient ? profBonus : 0) + (expertise ? profBonus : 0)
  hp.max            = hitDie + (conMod + hpBonus) * level  (level 1 uses max die)
  spellSaveDC       = 8 + profBonus + castingAbilityMod
  initiative        = dexMod

Phase 4: Return ResolvedCharacter
```

### Sub-resolvers (independently testable)

```
src/lib/resolver/
  index.ts            — resolveCharacter entry point
  abilities.ts        — resolveAbilities(base, grants, choices) → Record<AbilityKey, ResolvedAbility>
  proficiencies.ts    — resolveProficiencies(grants, choices) → proficiency sets + pending
  features.ts         — resolveFeatures(grants) → ResolvedFeature[]
  combat.ts           — resolveHp, resolveSpeed, resolveAC
  spellcasting.ts     — resolveSpellcasting(grants, profBonus, abilities)
  helpers.ts          — collectGrantsByType, makeChoiceKey utils
```

---

## 5. Resolved Character Type

### File: `src/types/resolved.ts`

```typescript
/** Every resolved value carries provenance (where it came from) */
export interface Sourced<T> {
  readonly value: T
  readonly sources: readonly SourceTag[]
}

export interface ResolvedAbility {
  readonly base: number
  readonly bonuses: readonly { readonly value: number; readonly source: SourceTag }[]
  readonly total: number
  readonly modifier: number
}

export interface ResolvedSkill {
  readonly ability: AbilityKey
  readonly proficient: boolean
  readonly expertise: boolean
  readonly bonus: number
  readonly sources: readonly SourceTag[]  // what granted proficiency/expertise
}

export interface ResolvedFeature {
  readonly feature: FeatureDef
  readonly source: SourceTag
}

export interface ResolvedSpellcasting {
  readonly ability: AbilityKey
  readonly spellSaveDC: number
  readonly spellAttackBonus: number
  readonly cantrips: readonly Sourced<string>[]
  readonly knownSpells: readonly Sourced<string>[]
  readonly alwaysPreparedSpells: readonly Sourced<string>[]
  readonly slots: readonly number[]
}

export interface ResolvedCharacter {
  readonly abilities: Readonly<Record<AbilityKey, ResolvedAbility>>

  readonly hitDie: Sourced<number>
  readonly hitPoints: {
    readonly max: number
    readonly perLevelBreakdown: readonly {
      readonly base: number; readonly conMod: number; readonly bonus: number
    }[]
  }

  readonly speed: Readonly<Record<string, Sourced<number>>>
  readonly initiative: number
  readonly proficiencyBonus: number
  readonly size: Sourced<SizeId>

  readonly savingThrows: Readonly<Record<AbilityKey, {
    readonly proficient: boolean
    readonly bonus: number
    readonly sources: readonly SourceTag[]
  }>>
  readonly skills: Readonly<Record<SkillId, ResolvedSkill>>
  readonly armorProficiencies: readonly Sourced<ArmorProficiencyId>[]
  readonly weaponProficiencies: readonly Sourced<WeaponProficiencyId>[]
  readonly toolProficiencies: readonly Sourced<ToolProficiencyId>[]
  readonly languages: readonly Sourced<LanguageId>[]

  readonly features: readonly ResolvedFeature[]

  readonly resistances: readonly Sourced<DamageTypeId>[]
  readonly immunities: readonly Sourced<DamageTypeId>[]

  readonly spellcasting: ResolvedSpellcasting | null

  readonly pendingChoices: readonly PendingChoice[]
}

export type PendingChoice =
  | { readonly type: 'ability-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly count: number; readonly value: number; readonly from: readonly AbilityKey[] | null }
  | { readonly type: 'skill-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly count: number; readonly from: readonly SkillId[] | null }
  | { readonly type: 'tool-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly count: number; readonly from: readonly ToolProficiencyId[] | null }
  | { readonly type: 'language-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly count: number; readonly from: readonly LanguageId[] | null }
  | { readonly type: 'expertise-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly count: number; readonly from: readonly SkillId[] | null }
  | { readonly type: 'asi'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly points: number }
  | { readonly type: 'subclass'; readonly choiceKey: ChoiceKey; readonly source: SourceTag }
  | { readonly type: 'equipment-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly options: readonly (readonly { itemId: string; quantity: number }[])[] }
```

---

## 6. React Integration Layer

### `useResolvedCharacter` hook

```typescript
// src/hooks/useResolvedCharacter.ts
export function useResolvedCharacter(build: CharacterBuild | null): ResolvedCharacter | null {
  return useMemo(() => {
    if (!build) return null
    const bundles = collectBundles(build)
    return resolveCharacter({
      baseAbilities: build.baseAbilities,
      level: build.appliedLevels.length,
      bundles,
      choices: build.choices,
    })
  }, [build])
}
```

This is `useMemo`, not a TanStack Query — the resolver is a pure synchronous computation over static data + stored choices. No network call.

### `collectBundles` — the bridge function

```typescript
// src/lib/sources/index.ts
export function collectBundles(build: CharacterBuild): readonly GrantBundle[] {
  const bundles: GrantBundle[] = []

  // 1. Race grants
  const race = getRaceSource(build.raceId)
  bundles.push({ source: { origin: 'race', id: build.raceId }, grants: race.grants })

  // 2. Class level grants (in order applied)
  for (const applied of build.appliedLevels) {
    const cls = getClassSource(applied.classId)
    const levelGrants = cls.levels[applied.classLevel - 1]
    bundles.push({
      source: { origin: 'class', id: applied.classId, level: applied.classLevel },
      grants: levelGrants.grants,
    })
  }

  // 3. Background grants
  const bg = getBackgroundSource(build.backgroundId)
  bundles.push({ source: { origin: 'background', id: build.backgroundId }, grants: bg.grants })

  // 4. Feat grants
  for (const featId of build.feats) {
    const feat = getFeatSource(featId)
    bundles.push({ source: { origin: 'feat', id: featId }, grants: feat.grants })
  }

  // 5. Active item grants
  for (const itemId of build.activeItems) {
    const item = getItemSource(itemId)
    bundles.push({ source: { origin: 'item', id: itemId }, grants: item.grants })
  }

  return bundles
}
```

### How the character builder uses PendingChoices

The builder no longer needs hardcoded step logic for "if race is X, show Y choices." Instead:

1. Player selects race → `build.raceId` updates
2. `useResolvedCharacter` re-runs → resolver emits PendingChoices for that race
3. Builder renders a generic `<ChoicePicker>` for each PendingChoice
4. Player makes a choice → stored in `build.choices[choiceKey]`
5. Resolver re-runs → PendingChoice disappears, grant is resolved

This makes the builder **data-driven**: adding a new race with new choice types requires zero UI code changes — just new source data.

### How the character sheet displays provenance

Every `Sourced<T>` value carries its `sources` array. The sheet can render:

```
Strength: 16 (+3)
  Base: 14  |  +2 from Dragonborn
```

---

## 7. File Organization

```
src/
  types/
    database.ts          — add CharacterBuild to Character interface
    grants.ts            — NEW: Grant union, FeatureDef, DamageTypeId
    sources.ts           — NEW: SourceTag, GrantBundle, RaceSource, ClassSource, etc.
    resolved.ts          — NEW: ResolvedCharacter, Sourced<T>, PendingChoice
    choices.ts           — NEW: CharacterBuild, AppliedLevel, ChoiceDecision, ChoiceKey
  lib/
    dnd-helpers.ts       — keep ID types and arrays (consumed by sources); remove merge logic over time
    sources/
      index.ts           — NEW: collectBundles, getRaceSource, getClassSource, etc.
      races.ts           — NEW: RACE_SOURCES array (converts DND_RACES to RaceSource format)
      classes.ts         — NEW: CLASS_SOURCES array (with 20 LevelUp entries per class)
      backgrounds.ts     — NEW: BACKGROUND_SOURCES
      feats.ts           — NEW: placeholder (empty array)
      items.ts           — NEW: placeholder (empty array)
    resolver/
      index.ts           — NEW: resolveCharacter main entry
      abilities.ts       — NEW: resolveAbilities sub-resolver
      proficiencies.ts   — NEW: resolveProficiencies sub-resolver
      features.ts        — NEW: resolveFeatures sub-resolver
      combat.ts          — NEW: resolveHp, resolveSpeed
      spellcasting.ts    — NEW: resolveSpellcasting
      helpers.ts         — NEW: utilities (collectGrantsByType, etc.)
      *.test.ts          — NEW: co-located tests per sub-resolver
  hooks/
    useResolvedCharacter.ts  — NEW: the React bridge
```

---

## 8. i18n Integration

Feature names and descriptions use the `gamedata` namespace:
- `gamedata:features.darkvision.name` → "Darkvision"
- `gamedata:features.darkvision.description` → "You can see in dim light..."
- `gamedata:features.rage.name` → "Rage"

Grant-granted proficiency names already have translation keys in gamedata (weapons, armor, tools, languages, skills).

SourceTag provenance can be displayed via:
- `gamedata:races.${source.id}` for race origins
- `gamedata:classes.${source.id}` + `common:characterSheet.level ${source.level}` for class origins

New translation keys needed in `gamedata.json`:
- `features.*` section for all racial/class features (name + description)
- `damageTypes.*` for resistance display

---

## 9. Current Bugs This Fixes

1. **Half-Elf ability scores**: Currently hardcoded as `{ cha: 2, int: 1, wis: 1 }`. Should be +2 CHA + player choice of two +1s. The `AbilityChoiceGrant` with `excludeFixed: true` models this correctly.

2. **Missing racial features**: Darkvision, Dwarven Resilience, Fey Ancestry, etc. are not represented anywhere in the current data model. They'll be `FeatureGrant`s on each race.

3. **Missing class features**: Second Wind, Action Surge, Rage, Sneak Attack, etc. don't exist in the data. They'll be `FeatureGrant`s at the appropriate class levels.

4. **No level awareness**: The system currently has no concept of what a character gains at each level. The `ClassSource.levels` array makes this explicit and declarative.

---

## 10. What This Enables (Future)

- **Issue #44 (Level-up wizard)**: Push to `appliedLevels` → resolver emits PendingChoices → UI walks player through decisions → done
- **Multiclassing**: `appliedLevels` already supports mixed classes; add multiclass proficiency rules to resolver
- **Character export/import**: `CharacterBuild` is a complete, portable representation
- **"What changed?" diff**: Compare `ResolvedCharacter` before and after a level-up to show the player exactly what they gained
- **Homebrew**: Future `ItemSource` and `FeatSource` let DMs create custom contributors using the same Grant vocabulary
- **Validation**: Resolver can detect invalid states (too many skill choices, ability scores over 20, etc.)

---

*Related: #44 (feat(leveling): level-up wizard UI and level-down undo) — this architecture is a prerequisite for that feature.*
