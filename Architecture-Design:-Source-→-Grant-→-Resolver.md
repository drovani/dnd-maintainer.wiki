> **Status**: Design — v4  
> **Scope**: Complete restructuring of character data model. All current UI components will need updating.  
> **Prerequisite reading**: [Wiki Home](https://github.com/drovani/dnd-maintainer/wiki), existing `dnd-helpers.ts`  > 

---

## Context

The D&D 5e character sheet has a fundamental problem: races, classes, backgrounds, feats, and items all contribute to many different parts of the character sheet (ability scores, proficiencies, features, HP, speed, AC, spellcasting, etc.), but the current codebase represents these as flat data structures with ad-hoc merge logic. This makes it impossible to:

- Answer "where did this bonus come from?" (provenance)
- Model player choices within a source (Half-Elf's +1 to two chosen abilities)
- Implement level-up/level-down (Issue #44) — there's no concept of "what does level 3 Fighter grant?"
- Add new contributor types (feats, magic items) without touching every consumer

This document defines the **Source → Grant → Resolver** architecture: a plugin-like system where each source declares typed grants, and a pure-function resolver merges them into a computed character sheet.

### What this replaces

This is a greenfield replacement of the character data model. The existing flat columns on the `characters` table (`abilities`, `saving_throws`, `skills`, `proficiencies`, `features`, `equipment`, `spells`, `hit_points_max`, `armor_class`, `initiative_bonus`, `proficiency_bonus`, `speed`, `hit_points_current`, `hit_points_temp`, `experience_points`, `is_npc`) are removed. A new `character_build_levels` table holds per-level build data. A new `character_items` table holds equipment. The `characters` table retains identity, physical traits, narrative, and pre-calculated display fields. There is no legacy migration path — existing character data is not preserved.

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
| **CharacterBuild** | The in-memory object reconstructed from the character record + build level rows. Input to the resolver. |
| **ResolvedCharacter** | The computed output: final ability scores, proficiencies, features, HP, AC, etc. Never stored — always derived. |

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
│               CharacterProvider (React Context)                 │
│  - Reconstructs CharacterBuild from character + build rows      │
│  - Runs resolveCharacter(build) via useMemo                     │
│  - Exposes: { build, resolved, updateBuild, makeChoice, ... }   │
└─────────┬────────────────────────────┬──────────────────────────┘
          │                            │
    ┌─────┴──────┐              ┌──────┴─────────┐
    │  Resolver  │              │ Source Lookup  │
    │  (pure fn) │ ◄─────────── │ collectBundles │
    │  No I/O    │   bundles    │ getRaceSource  │
    │  No state  │              │ getClassSource │
    └─────┬──────┘              │ getSubclass... │
          │                     └──────┬─────────┘
          │ reads                      │ reads
          ▼                            ▼
┌────────────────────────┐   ┌──────────────────────┐
│ CharacterBuild         │   │ Static Source Data   │
│ (reconstructed from    │   │ (TypeScript files)   │
│  character table +     │   │ - races.ts           │
│  build level rows +    │   │ - classes.ts         │
│  equipped items)       │   │ - subclasses.ts      │
│ - raceId (from char)   │   │ - backgrounds.ts     │
│ - backgroundId (char)  │   │ - feats.ts           │
│ - appliedLevels (rows) │   │ - items.ts           │
│ - choices (rows)       │   │                      │
│ - hpRolls (rows)       │   │                      │
└────────────────────────┘   └──────────────────────┘
```

---

## 1. Grant Type System

Grants are a **discriminated union** on `type`. Each variant carries exactly the data the resolver needs to merge it. Every grant that requires a player decision carries a stable `key` for persistent choice identification.

Note: **Size is not a grant.** Size is a physical trait stored on the character record, set during creation based on racial defaults. It does not flow through the grant/resolver system because it is not computed or modified by class, background, or feat sources.

### File: `src/types/grants.ts`

```typescript
// --- Damage types ---
export const DAMAGE_TYPES = [
  'acid', 'bludgeoning', 'cold', 'fire', 'force', 'lightning',
  'necrotic', 'poison', 'psychic', 'radiant', 'thunder',
] as const
export type DamageTypeId = (typeof DAMAGE_TYPES)[number]

// --- Feature definition ---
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
  readonly key: string
  readonly count: number
  readonly value: number
  readonly from: readonly AbilityKey[] | null  // null = any
  readonly excludeFixed: boolean
}

export interface ProficiencyGrant {
  readonly type: 'proficiency'
  readonly category: 'armor' | 'weapon' | 'tool' | 'saving-throw' | 'language'
  readonly ids: readonly string[]
}

export interface ProficiencyChoiceGrant {
  readonly type: 'proficiency-choice'
  readonly key: string
  readonly category: 'skill' | 'tool' | 'language'
  readonly count: number
  readonly from: readonly string[] | null
}

export interface SkillExpertiseGrant {
  readonly type: 'skill-expertise'
  readonly key: string
  readonly count: number
  readonly from: readonly SkillId[] | null
}

export interface FeatureGrant {
  readonly type: 'feature'
  readonly feature: FeatureDef
}

export interface SpeedGrant {
  readonly type: 'speed'
  readonly mode: 'walk' | 'swim' | 'fly' | 'climb' | 'burrow'
  readonly operation: 'set' | 'add'
  readonly value: number
}

export interface HitDieGrant {
  readonly type: 'hit-die'
  readonly die: 6 | 8 | 10 | 12
}

export interface HpBonusGrant {
  readonly type: 'hp-bonus'
  readonly perLevel: number
}

export interface ResistanceGrant {
  readonly type: 'resistance'
  readonly damageType: DamageTypeId
  readonly level: 'resistance' | 'immunity'
}

export interface ArmorClassGrant {
  readonly type: 'armor-class'
  readonly calculation: AcCalculation
}

export type AcCalculation =
  | { readonly mode: 'armored' }
  | { readonly mode: 'unarmored'; readonly formula: UnarmoredFormula }
  | { readonly mode: 'natural'; readonly baseAc: number }

export type UnarmoredFormula = 'barbarian' | 'monk'

export interface AcBonusGrant {
  readonly type: 'ac-bonus'
  readonly value: number
  readonly condition?: string
}

export interface SpellcastingGrant {
  readonly type: 'spellcasting'
  readonly ability: AbilityKey
  readonly progression: 1 | 0.5 | 0.333
  readonly pactMagic: boolean
}

export interface SpellGrant {
  readonly type: 'spell'
  readonly spellId: string
  readonly spellLevel: number
  readonly mode: 'always-known' | 'cantrip' | 'counts-against-known'
}

export interface AsiGrant {
  readonly type: 'asi'
  readonly key: string
  readonly points: number
}

export interface SubclassGrant {
  readonly type: 'subclass'
  readonly key: string
  readonly classId: ClassId
}

export interface EquipmentGrant {
  readonly type: 'equipment'
  readonly items: readonly { readonly itemId: string; readonly quantity: number }[]
}

export interface EquipmentChoiceGrant {
  readonly type: 'equipment-choice'
  readonly key: string
  readonly options: readonly (readonly { readonly itemId: string; readonly quantity: number }[])[]
}

export type Grant =
  | AbilityBonusGrant   | AbilityChoiceGrant
  | ProficiencyGrant    | ProficiencyChoiceGrant | SkillExpertiseGrant
  | FeatureGrant        | SpeedGrant
  | HitDieGrant         | HpBonusGrant           | ResistanceGrant
  | ArmorClassGrant     | AcBonusGrant
  | SpellcastingGrant   | SpellGrant             | AsiGrant
  | SubclassGrant       | EquipmentGrant         | EquipmentChoiceGrant
```

### Stable choice keys

Grants that require player decisions carry a `key: string` field. This is a human-readable, stable identifier authored at the source data level. Examples:

- `"halfelf-ability-choice"` — Half-Elf's pick-two-abilities grant
- `"fighter-1-skill-choice"` — Fighter level 1 skill proficiency choice
- `"fighter-4-asi"` — Fighter's ASI at level 4
- `"fighter-3-subclass"` — Fighter's subclass selection at level 3
- `"soldier-skill-choice"` — Soldier background's skill proficiency choice

Keys are globally unique across all sources. Convention: `"{source}-{level?}-{description}"`.

### How the union handles edge cases

| D&D Rule | Grant representation |
|----------|---------------------|
| Half-Elf: +2 CHA, +1 to two others | `AbilityBonusGrant(cha, 2)` + `AbilityChoiceGrant(key: "halfelf-ability-choice", count: 2, value: 1, from: null, excludeFixed: true)` |
| Rogue: 4 skill proficiencies | `ProficiencyChoiceGrant(key: "rogue-1-skill-choice", category: 'skill', count: 4, from: [...rogue skills])` |
| Bard: any 3 skills | `ProficiencyChoiceGrant(key: "bard-1-skill-choice", category: 'skill', count: 3, from: null)` |
| Fighter extra ASIs (levels 6,8,12,14,16,19) | `AsiGrant(key: "fighter-6-asi", points: 2)` in those levels' grant arrays |
| Dwarven Toughness (+1 HP/level) | `HpBonusGrant(perLevel: 1)` |
| Tiefling: fire resistance | `ResistanceGrant(damageType: 'fire', level: 'resistance')` |
| Wood Elf: 35 ft speed | `SpeedGrant(mode: 'walk', operation: 'set', value: 35)` |
| Barbarian Fast Movement (level 5) | `SpeedGrant(mode: 'walk', operation: 'add', value: 10)` |
| Barbarian Unarmored Defense | `ArmorClassGrant(calculation: { mode: 'unarmored', formula: 'barbarian' })` |

---

## 2. Source Definitions

### File: `src/types/sources.ts`

```typescript
// --- Provenance tag: identifies where a grant came from ---
export type SourceTag =
  | { readonly origin: 'race'; readonly id: RaceId }
  | { readonly origin: 'class'; readonly id: ClassId; readonly level: number }
  | { readonly origin: 'subclass'; readonly id: string; readonly classId: ClassId; readonly level: number }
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
  readonly defaultSize: SizeId        // used to pre-populate character.size on creation
  readonly defaultSpeed: number       // used by SpeedGrant, but kept here for reference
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

export interface SubclassSource {
  readonly id: string
  readonly classId: ClassId
  readonly features: readonly SubclassFeature[]
}

export interface SubclassFeature {
  readonly classLevel: number
  readonly grants: readonly Grant[]
}

export interface BackgroundSource {
  readonly id: BackgroundId
  readonly grants: readonly Grant[]
}

export interface FeatSource {
  readonly id: string
  readonly prerequisites: readonly FeatPrerequisite[]
  readonly grants: readonly Grant[]
}

export type FeatPrerequisite =
  | { readonly type: 'ability-minimum'; readonly ability: AbilityKey; readonly minimum: number }
  | { readonly type: 'proficiency'; readonly category: 'armor' | 'weapon'; readonly id: string }
  | { readonly type: 'spellcasting' }
  | { readonly type: 'class-feature'; readonly featureId: string }
  | { readonly type: 'level-minimum'; readonly level: number }

export interface ItemSource {
  readonly id: string
  readonly grants: readonly Grant[]
  readonly requiresAttunement: boolean
}
```

### Example: Dwarf (Hill) as a RaceSource

```typescript
export const RACE_SOURCES: readonly RaceSource[] = [
  {
    id: 'dwarf-hill',
    defaultSize: 'medium',
    defaultSpeed: 25,
    grants: [
      { type: 'ability-bonus', ability: 'con', value: 2 },
      { type: 'ability-bonus', ability: 'wis', value: 1 },
      { type: 'speed', mode: 'walk', operation: 'set', value: 25 },
      { type: 'proficiency', category: 'language', ids: ['common', 'dwarvish'] },
      { type: 'hp-bonus', perLevel: 1 },
      { type: 'feature', feature: { id: 'darkvision' } },
      { type: 'feature', feature: { id: 'dwarven-resilience' } },
      { type: 'resistance', damageType: 'poison', level: 'resistance' },
    ],
  },
]
```

Note: `defaultSize` and `defaultSpeed` on `RaceSource` are metadata used by the builder UI to pre-populate character fields. The `SpeedGrant` within `grants` is what the resolver actually uses. Size is stored directly on the character record.

### Example: Fighter as a ClassSource (abbreviated)

```typescript
export const CLASS_SOURCES: readonly ClassSource[] = [
  {
    id: 'fighter',
    primaryAbility: 'str',
    levels: [
      { grants: [
        { type: 'hit-die', die: 10 },
        { type: 'proficiency', category: 'armor', ids: ['light', 'medium', 'heavy', 'shields'] },
        { type: 'proficiency', category: 'weapon', ids: ['simple', 'martial'] },
        { type: 'proficiency', category: 'saving-throw', ids: ['str', 'con'] },
        { type: 'proficiency-choice', key: 'fighter-1-skill-choice', category: 'skill', count: 2,
          from: ['acrobatics', 'animalhandling', 'athletics', 'history',
                 'insight', 'intimidation', 'perception', 'survival'] },
        { type: 'armor-class', calculation: { mode: 'armored' } },
        { type: 'feature', feature: { id: 'fighting-style' } },
        { type: 'feature', feature: { id: 'second-wind', usesPerRest: 'short', usesCount: 1 } },
      ]},
      { grants: [
        { type: 'feature', feature: { id: 'action-surge', usesPerRest: 'short', usesCount: 1 } },
      ]},
      { grants: [
        { type: 'subclass', key: 'fighter-3-subclass', classId: 'fighter' },
      ]},
      { grants: [
        { type: 'asi', key: 'fighter-4-asi', points: 2 },
      ]},
      { grants: [
        { type: 'feature', feature: { id: 'extra-attack' } },
      ]},
      { grants: [
        { type: 'asi', key: 'fighter-6-asi', points: 2 },
      ]},
      // ... levels 7-20
    ],
  },
]
```

### Example: Champion subclass

```typescript
export const SUBCLASS_SOURCES: readonly SubclassSource[] = [
  {
    id: 'champion',
    classId: 'fighter',
    features: [
      { classLevel: 3, grants: [
        { type: 'feature', feature: { id: 'improved-critical' } },
      ]},
      { classLevel: 7, grants: [
        { type: 'feature', feature: { id: 'remarkable-athlete' } },
      ]},
      { classLevel: 10, grants: [
        { type: 'feature', feature: { id: 'additional-fighting-style' } },
      ]},
      { classLevel: 15, grants: [
        { type: 'feature', feature: { id: 'superior-critical' } },
      ]},
      { classLevel: 18, grants: [
        { type: 'feature', feature: { id: 'survivor' } },
      ]},
    ],
  },
]
```

---

## 3. Database Schema

The data model spans three tables: `characters` (identity, physical traits, narrative, pre-calculated display fields), `character_build_levels` (per-level build rows), and `character_items` (equipment).

### `characters` table

Race, background, and size are authoritative on this table — they are identity/physical attributes, not build mechanics. Class and subclass are pre-calculated convenience fields populated at save time for list queries. For multiclass characters, `class` uses a hyphenated format like `"fighter-druid"`.

```sql
CREATE TABLE characters (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id uuid NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    created_at timestamptz NOT NULL DEFAULT (now() AT TIME ZONE 'utc'),
    updated_at timestamptz NOT NULL DEFAULT (now() AT TIME ZONE 'utc'),

    -- Identity
    name text NOT NULL,
    player_name text,
    character_type text NOT NULL DEFAULT 'pc'
      CHECK (character_type IN ('pc', 'npc')),
    race text,
    background text,
    alignment text,
    gender text,
    portrait_url text,

    -- Physical traits (race-agnostic, player-authored)
    size text,              -- pre-populated from RaceSource.defaultSize, editable
    age text,
    height text,
    weight text,
    eye_color text,
    hair_color text,
    skin_color text,

    -- Pre-calculated from build (populated at save time, for list queries)
    class text,             -- calculated: primary class or "fighter-druid" for multiclass
    subclass text,          -- calculated: primary subclass
    level integer NOT NULL DEFAULT 0,
    hit_points_max integer,
    armor_class integer,
    speed integer,
    proficiency_bonus integer,

    -- Narrative
    personality_traits text,
    ideals text,
    bonds text,
    flaws text,
    appearance text,
    backstory text,
    notes text,

    -- Status
    status text NOT NULL DEFAULT 'draft'
      CHECK (status IN ('draft', 'ready')),
    is_active boolean NOT NULL DEFAULT true
);

CREATE TRIGGER characters_updated_at_trigger
BEFORE UPDATE ON characters
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE INDEX idx_characters_campaign_id ON characters(campaign_id);
```

### `character_build_levels` table

Each character has one row per level, plus a sequence 0 "creation row" for base ability setup and creation-time choices (racial ability picks, background skill selections, etc.). Soft deletes via `deleted_at` support level-down undo.

Race and background are NOT on this table — they live on the character record. Sequence 0 exists only for the mechanical decisions tied to character creation.

```sql
CREATE TABLE character_build_levels (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    character_id uuid NOT NULL REFERENCES characters(id) ON DELETE CASCADE,
    sequence integer NOT NULL,

    -- Creation row (sequence 0): ability setup
    base_abilities jsonb,              -- non-null for sequence 0: {"str":15,...}
    ability_method text,               -- non-null for sequence 0

    -- Level rows (sequence 1+): class progression
    class_id text,                     -- non-null for sequence 1+
    class_level integer,               -- level within this class, non-null for sequence 1+

    -- Promoted common choices (sequence 1+ only)
    subclass_id text,                  -- set on the level where subclass is chosen
    asi_allocation jsonb,              -- e.g. {"str":1,"con":1}, null if no ASI
    feat_id text,                      -- if feat taken instead of ASI

    -- Per-level data (sequence 1+ only)
    hp_roll integer,                   -- null = max die (L1) or average

    -- Remaining choices as JSONB catch-all (both sequence 0 and 1+)
    choices jsonb NOT NULL DEFAULT '{}',

    -- Soft delete
    deleted_at timestamptz,

    created_at timestamptz NOT NULL DEFAULT (now() AT TIME ZONE 'utc'),

    -- Constraints
    UNIQUE (character_id, sequence),
    CHECK (asi_allocation IS NULL OR feat_id IS NULL),
    CHECK (
      (sequence = 0 AND class_id IS NULL AND class_level IS NULL)
      OR
      (sequence > 0 AND class_id IS NOT NULL AND class_level IS NOT NULL)
    )
);

CREATE INDEX idx_build_levels_character
  ON character_build_levels(character_id, sequence)
  WHERE deleted_at IS NULL;
```

### `character_items` table

Equipment and magic items, owned by a character. Equipped items with an `ItemSource` feed into the resolver via `collectBundles`.

```sql
CREATE TABLE character_items (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    character_id uuid NOT NULL REFERENCES characters(id) ON DELETE CASCADE,
    item_id text NOT NULL,
    quantity integer NOT NULL DEFAULT 1,
    equipped boolean NOT NULL DEFAULT false,
    attuned boolean NOT NULL DEFAULT false,
    created_at timestamptz NOT NULL DEFAULT (now() AT TIME ZONE 'utc'),
    updated_at timestamptz NOT NULL DEFAULT (now() AT TIME ZONE 'utc')
);

CREATE INDEX idx_character_items_character ON character_items(character_id);
```

### Row lifecycle

```
Character creation:
  1. INSERT into characters (name, campaign_id, race, background, size,
     alignment, identity fields)
  2. INSERT sequence 0 row (base_abilities, ability_method, creation choices)
  3. INSERT sequence 1 row (first class level, hp_roll: null for max die)
  4. UPDATE characters with pre-calculated fields (class, level, HP, AC, etc.)

Level-up:
  1. INSERT new sequence N row (class_id, class_level, hp_roll)
  2. UPDATE characters SET level = N, and other pre-calculated fields

Level-down (soft delete):
  1. UPDATE sequence N SET deleted_at = now()
  2. UPDATE characters with recalculated pre-calculated fields

Level-down then re-level (conflict):
  Soft-deleted row exists at sequence N. Player chooses:
  a) Overwrite: hard-delete the soft-deleted row, insert new row
  b) Clone & archive: copy character + all active build rows into a
     new character, archive the original, push new level onto the clone

Choice made at a level:
  1. UPDATE the level's row: set promoted column (subclass_id,
     asi_allocation, feat_id) or merge into choices JSONB
  2. UPDATE characters with new pre-calculated values
```

---

## 4. Persisted Data: CharacterBuild

The `CharacterBuild` is an **in-memory object** reconstructed from the character record + build level rows + equipped items. It is the resolver's input.

### File: `src/types/choices.ts`

```typescript
export type ChoiceKey = string

export type ChoiceDecision =
  | { readonly type: 'ability-choice'; readonly abilities: readonly AbilityKey[] }
  | { readonly type: 'skill-choice'; readonly skills: readonly SkillId[] }
  | { readonly type: 'tool-choice'; readonly tools: readonly ToolProficiencyId[] }
  | { readonly type: 'language-choice'; readonly languages: readonly LanguageId[] }
  | { readonly type: 'expertise-choice'; readonly skills: readonly SkillId[] }
  | { readonly type: 'asi'; readonly allocation: Partial<Record<AbilityKey, number>> }
  | { readonly type: 'subclass'; readonly subclassId: string }
  | { readonly type: 'equipment-choice'; readonly optionIndex: number }

export interface AppliedLevel {
  readonly classId: ClassId
  readonly classLevel: number
}

export interface CharacterBuild {
  readonly raceId: RaceId                // from character.race
  readonly backgroundId: BackgroundId    // from character.background
  readonly baseAbilities: AbilityScores  // from sequence 0 row
  readonly abilityMethod: 'standard-array' | 'point-buy' | 'rolling'
  readonly appliedLevels: readonly AppliedLevel[]
  readonly choices: Readonly<Record<ChoiceKey, ChoiceDecision>>
  readonly feats: readonly string[]
  readonly activeItems: readonly string[]  // equipped item IDs from character_items
  readonly hpRolls: readonly (number | null)[]
}
```

### Reconstruction function

```typescript
// src/lib/build-reconstruction.ts

interface CharacterIdentity {
  race: RaceId
  background: BackgroundId
}

export function reconstructBuild(
  character: CharacterIdentity,
  rows: BuildLevelRow[],        // sorted by sequence, soft-deletes excluded
  equippedItems: string[],      // item_ids where equipped = true
): CharacterBuild {
  const creationRow = rows.find(r => r.sequence === 0)
  if (!creationRow) throw new Error('Missing creation row (sequence 0)')

  const levelRows = rows.filter(r => r.sequence > 0)

  const choices: Record<ChoiceKey, ChoiceDecision> = {}

  // Merge creation row choices (racial picks, background selections)
  if (creationRow.choices) {
    Object.assign(choices, creationRow.choices)
  }

  // Merge level row choices + promoted columns
  for (const row of levelRows) {
    if (row.subclass_id) {
      choices[`${row.class_id}-${row.class_level}-subclass`] = {
        type: 'subclass', subclassId: row.subclass_id,
      }
    }
    if (row.asi_allocation) {
      choices[`${row.class_id}-${row.class_level}-asi`] = {
        type: 'asi', allocation: row.asi_allocation,
      }
    }
    if (row.choices) {
      Object.assign(choices, row.choices)
    }
  }

  return {
    raceId: character.race,
    backgroundId: character.background,
    baseAbilities: creationRow.base_abilities as AbilityScores,
    abilityMethod: creationRow.ability_method as CharacterBuild['abilityMethod'],
    appliedLevels: levelRows.map(r => ({
      classId: r.class_id as ClassId,
      classLevel: r.class_level!,
    })),
    hpRolls: levelRows.map(r => r.hp_roll),
    choices,
    feats: levelRows.filter(r => r.feat_id).map(r => r.feat_id!),
    activeItems: equippedItems,
  }
}
```

This function is pure and testable. It is the single mapping layer between the relational storage shape and the resolver's expected input.

### Validation

The reconstructed `CharacterBuild` is validated with a Zod schema. See the supplementary **Validation Schema** document.

---

## 5. Resolver

The resolver is a **pure, synchronous function**. No I/O, no React, no hooks.

### File: `src/lib/resolver/index.ts`

```typescript
export interface ResolverInput {
  readonly baseAbilities: AbilityScores
  readonly level: number
  readonly bundles: readonly GrantBundle[]
  readonly choices: Readonly<Record<ChoiceKey, ChoiceDecision>>
  readonly hpRolls: readonly (number | null)[]
}

export function resolveCharacter(input: ResolverInput): ResolvedCharacter
```

### Processing phases

```
Phase 1: Flatten
  Collect all grants from all bundles into TaggedGrant[] = { grant, source }[]

Phase 2: Resolve by type
  ┌────────────────────┬──────────────────────────────────────────────┐
  │ Grant type         │ Merge strategy                               │
  ├────────────────────┼──────────────────────────────────────────────┤
  │ ability-bonus      │ Sum per ability. Multiple sources stack.     │
  │ ability-choice     │ Lookup choice → apply as bonus, or emit      │
  │                    │ PendingChoice.                               │
  │ proficiency        │ Set union per category. Dedup.               │
  │ proficiency-choice │ Lookup choice → merge into set, or emit      │
  │                    │ PendingChoice.                               │
  │ skill-expertise    │ Lookup choice → flag skills, or emit         │
  │                    │ PendingChoice.                               │
  │ feature            │ Append (features never conflict).            │
  │ speed              │ Per mode: apply all 'set' (take highest),    │
  │                    │ then sum all 'add' on top.                   │
  │ hit-die            │ Last wins per class.                         │
  │ hp-bonus           │ Sum all perLevel values.                     │
  │ resistance         │ Dedup per damage type. Immunity > resistance.│
  │ armor-class        │ Collect all calculations. Compute each.      │
  │                    │ Effective = highest base + sum of ac-bonus.  │
  │ ac-bonus           │ Sum all bonuses, apply to active calculation.│
  │ spellcasting       │ One setup per class.                         │
  │ spell              │ Append to cantrip/known/always-prepared.     │
  │ asi                │ Lookup choice → apply as ability bonus,      │
  │                    │ or emit PendingChoice.                       │
  │ subclass           │ Lookup choice → load subclass grants,        │
  │                    │ or emit PendingChoice.                       │
  │ equipment          │ Collect into list.                           │
  │ equipment-choice   │ Lookup choice, or emit PendingChoice.        │
  └────────────────────┴──────────────────────────────────────────────┘

Phase 3: Derive computed values
  ability.total     = base + sum(bonuses), capped at 20
  ability.modifier  = floor((total - 10) / 2)
  proficiencyBonus  = getProficiencyBonus(level)
  skill.bonus       = abilityMod + (proficient ? profBonus : 0)
                                 + (expertise ? profBonus : 0)
  hp.max            = sum of perLevelBreakdown
    level 1:  hitDie (max value) + conMod + hpBonus
    level N:  (hpRolls[N-1] ?? averageForDie) + conMod + hpBonus
    averageForDie = ceil(die / 2) + 1
  ac.armored        = equipped armor AC + min(dexMod, armorDexCap) + shield
  ac.unarmored.barb = 10 + dexMod + conMod
  ac.unarmored.monk = 10 + dexMod + wisMod
  ac.effective      = max(available calculations) + sum(ac-bonus grants)
  spellSaveDC       = 8 + profBonus + castingAbilityMod
  initiative        = dexMod

Phase 4: Return ResolvedCharacter
```

### `collectBundles`

```typescript
export function collectBundles(build: CharacterBuild): readonly GrantBundle[] {
  const bundles: GrantBundle[] = []

  // 1. Race grants (race ID comes from character record via build)
  const race = getRaceSource(build.raceId)
  if (race) {
    bundles.push({ source: { origin: 'race', id: build.raceId }, grants: race.grants })
  }

  // 2. Class level grants
  for (const applied of build.appliedLevels) {
    const cls = getClassSource(applied.classId)
    if (!cls) continue

    const levelGrants = cls.levels[applied.classLevel - 1]
    if (!levelGrants) continue

    bundles.push({
      source: { origin: 'class', id: applied.classId, level: applied.classLevel },
      grants: levelGrants.grants,
    })

    // Subclass grant injection
    for (const grant of levelGrants.grants) {
      if (grant.type === 'subclass') {
        const choice = build.choices[grant.key]
        if (choice?.type === 'subclass') {
          const subclass = getSubclassSource(choice.subclassId)
          if (subclass) {
            for (const feature of subclass.features) {
              if (applied.classLevel >= feature.classLevel) {
                bundles.push({
                  source: { origin: 'subclass', id: subclass.id,
                            classId: subclass.classId, level: feature.classLevel },
                  grants: feature.grants,
                })
              }
            }
          }
        }
      }
    }
  }

  // 3. Background grants (background ID comes from character record via build)
  const bg = getBackgroundSource(build.backgroundId)
  if (bg) {
    bundles.push({ source: { origin: 'background', id: build.backgroundId }, grants: bg.grants })
  }

  // 4. Feat grants
  for (const featId of build.feats) {
    const feat = getFeatSource(featId)
    if (feat) {
      bundles.push({ source: { origin: 'feat', id: featId }, grants: feat.grants })
    }
  }

  // 5. Equipped item grants
  for (const itemId of build.activeItems) {
    const item = getItemSource(itemId)
    if (item) {
      bundles.push({ source: { origin: 'item', id: itemId }, grants: item.grants })
    }
  }

  return bundles
}
```

### Sub-resolvers

```
src/lib/resolver/
  index.ts            — resolveCharacter entry point
  abilities.ts        — resolveAbilities
  proficiencies.ts    — resolveProficiencies
  features.ts         — resolveFeatures
  combat.ts           — resolveHp, resolveSpeed, resolveAc
  spellcasting.ts     — resolveSpellcasting
  helpers.ts          — collectGrantsByType, type guards
  *.test.ts           — co-located tests
```

---

## 6. Resolved Character Type

Note: Size is NOT part of `ResolvedCharacter`. It is a physical trait stored on the character record and read directly by the UI. The resolver does not compute or modify it.

### File: `src/types/resolved.ts`

```typescript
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
  readonly sources: readonly SourceTag[]
}

export interface ResolvedFeature {
  readonly feature: FeatureDef
  readonly source: SourceTag
}

export interface ResolvedArmorClass {
  readonly calculations: readonly {
    readonly mode: string
    readonly baseValue: number
    readonly source: SourceTag
  }[]
  readonly bonuses: readonly Sourced<number>[]
  readonly effective: number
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
      readonly level: number
      readonly base: number
      readonly rolled: boolean
      readonly conMod: number
      readonly bonus: number
      readonly total: number
    }[]
  }

  readonly speed: Readonly<Record<string, Sourced<number>>>
  readonly initiative: number
  readonly proficiencyBonus: number
  readonly armorClass: ResolvedArmorClass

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
  | { readonly type: 'subclass'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly classId: ClassId }
  | { readonly type: 'equipment-choice'; readonly choiceKey: ChoiceKey; readonly source: SourceTag
      readonly options: readonly (readonly { itemId: string; quantity: number }[])[] }
```

---

## 7. React Integration Layer

See the supplementary **React Integration Design** document for the full `CharacterProvider` implementation.

### Summary

The `CharacterProvider` wraps the builder and character sheet pages. It:

- Loads the character record + build level rows + equipped items from Supabase
- Runs `reconstructBuild()` to assemble a `CharacterBuild`
- Runs `resolveCharacter()` via `useMemo` to produce `ResolvedCharacter`
- Exposes `{ character, build, resolved, makeChoice, levelUp, levelDown, ... }` via context

Components use `useCharacterContext()` to read:
- `character` for identity, physical traits (including size), and narrative
- `resolved` for all computed mechanical values
- Mutation helpers for build changes

### Data-driven builder

The builder is **data-driven**: adding a new race with new choice types requires zero UI code changes — just new source data.

1. Player selects race → character record updates `race`
2. `reconstructBuild` uses new `race` → `collectBundles` includes new race grants
3. Resolver emits PendingChoices for that race
4. Builder renders a generic `<ChoicePicker>` for each PendingChoice
5. Player makes a choice → stored in creation row's `choices` JSONB
6. Resolver re-runs → PendingChoice disappears, grant is resolved

### Provenance display

```
Strength: 16 (+3)
  Base: 14  |  +2 from Dragonborn

AC: 16  (Unarmored Defense)
  10 + 3 DEX + 2 CON + 1 Shield (equipped)
```

---

## 8. File Organization

```
src/
  types/
    database.ts          — Character interface (identity, physical, narrative, pre-calced)
    grants.ts            — Grant union, FeatureDef, DamageTypeId, AcCalculation
    sources.ts           — SourceTag, GrantBundle, all Source interfaces, FeatPrerequisite
    resolved.ts          — ResolvedCharacter, Sourced<T>, PendingChoice, ResolvedArmorClass
    choices.ts           — CharacterBuild, AppliedLevel, ChoiceDecision, ChoiceKey
  lib/
    dnd-helpers.ts       — keep ID types and arrays; remove merge logic
    build-reconstruction.ts — reconstructBuild() function
    schemas/
      character-build.ts — Zod validation schema
    sources/
      index.ts           — collectBundles, lookup functions
      races.ts           — RACE_SOURCES
      classes.ts         — CLASS_SOURCES
      subclasses.ts      — SUBCLASS_SOURCES
      backgrounds.ts     — BACKGROUND_SOURCES
      feats.ts           — FEAT_SOURCES (placeholder)
      items.ts           — ITEM_SOURCES (placeholder)
    resolver/
      index.ts           — resolveCharacter entry point
      abilities.ts       — resolveAbilities
      proficiencies.ts   — resolveProficiencies
      features.ts        — resolveFeatures
      combat.ts          — resolveHp, resolveSpeed, resolveAc
      spellcasting.ts    — resolveSpellcasting
      helpers.ts         — utilities
      *.test.ts          — co-located tests
  hooks/
    useResolvedCharacter.ts  — useMemo bridge
    useCharacterContext.tsx   — CharacterProvider + context
```

---

## 9. i18n Integration

Feature names and descriptions use the `gamedata` namespace:
- `gamedata:features.darkvision.name` → "Darkvision"
- `gamedata:features.darkvision.description` → "You can see in dim light..."

SourceTag provenance:
- `gamedata:races.${source.id}` for race origins
- `gamedata:classes.${source.id}` + level for class origins
- `gamedata:subclasses.${source.id}` for subclass origins

New translation keys needed in `gamedata.json`:
- `features.*` for all racial/class/subclass features
- `damageTypes.*` for resistance display
- `subclasses.*` for subclass names

---

## 10. Current Bugs This Fixes

1. **Half-Elf ability scores**: Currently hardcoded. `AbilityChoiceGrant` with `excludeFixed: true` models it correctly.
2. **Missing racial features**: Darkvision, Dwarven Resilience, etc. now exist as `FeatureGrant`s.
3. **Missing class features**: Second Wind, Action Surge, etc. now exist as `FeatureGrant`s.
4. **No level awareness**: `ClassSource.levels` makes per-level grants explicit and declarative.
5. **No AC calculation**: `ArmorClassGrant` computes AC from class/equipment/abilities.

---

## 11. What This Enables (Future)

- **Issue #44 (Level-up wizard)**: INSERT new build level row → resolver emits PendingChoices → done
- **Multiclassing**: `appliedLevels` supports mixed classes; add multiclass proficiency rules to resolver
- **Character export/import**: `CharacterBuild` is a complete, portable representation
- **"What changed?" diff**: Compare `ResolvedCharacter` before and after a level-up
- **Homebrew**: Future `ItemSource` and `FeatSource` let DMs create custom contributors
- **Validation**: Resolver can detect invalid states
- **Clone & archive**: Copy character + all active build rows into a new character when branching
- **Session state**: Separate from character definition; tracked in its own table/UI
- **Form-fillable PDF export**: `ResolvedCharacter` provides every field needed

---

## 12. Progressive Rollout

See the supplementary **Progressive Rollout Plan**.

| Phase | Scope | Key Validation |
|-------|-------|----------------|
| 0 | Type system + resolver skeleton + DB migration | Compiles, empty input → default output |
| 1 | Human + Fighter level 1 | Full vertical slice: source → resolver → UI |
| 2 | Fighter levels 2–5 + Champion subclass | Level-up/down, subclass injection, ASI |
| 3 | Half-Elf | AbilityChoiceGrant with excludeFixed |
| 4 | Wizard level 1 | Spellcasting sub-resolver |
| 5 | Remaining PHB races | Data entry + edge case tests |
| 6 | Remaining PHB classes (level 1) | Each class's unique grant profile |
| 7 | All classes levels 2–20 | Long tail of features + subclasses |
| 8 | Backgrounds, then feats | Simple grants, then prerequisite system |

## Supplementary Documents

- **Progressive Rollout Plan** — Phase-by-phase implementation guide with acceptance criteria
- **Consumer Migration Map** — Audit of every existing component needing updates
- **React Integration Design** — CharacterProvider context, memoization, autosave
- **Validation Schema** — Zod schema definition and validation strategy