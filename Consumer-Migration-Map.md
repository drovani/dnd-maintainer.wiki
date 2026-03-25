> **Parent document**: [[Architecture Design: Source → Grant → Resolver|Architecture-Design:-Source-→-Grant-→-Resolver]]  
> **Purpose**: Audit of every existing component, hook, and utility that reads from the current character data model, with the migration path.  

---

## Overview

The new data model spans three tables:

| Table | Purpose |
|-------|---------|
| `characters` | Identity (race, background, size), physical traits, narrative, pre-calculated display fields |
| `character_build_levels` | Per-level build rows (sequence 0 = creation mechanics, 1+ = class levels) |
| `character_items` | Equipment and magic items with equipped/attuned state |

A `reconstructBuild()` function assembles the character record + build rows + equipped items into a `CharacterBuild` for the resolver.

---

## Types Layer

### `src/types/database.ts` — Character interface

**Remove**: abilities, saving_throws, skills, proficiencies, features, equipment, spells, hit_points_max, hit_points_current, hit_points_temp, armor_class, initiative_bonus, proficiency_bonus, speed, experience_points, is_npc.

**Keep**: id, timestamps, campaign_id, name, player_name, character_type, race, background, alignment, gender, portrait_url, personality_traits, ideals, bonds, flaws, appearance, backstory, notes, status, is_active.

**Add**: size, age, height, weight, eye_color, hair_color, skin_color (physical traits). Pre-calculated: class (calculated, e.g. `"fighter-druid"`), subclass (calculated), level, hit_points_max, armor_class, speed, proficiency_bonus.

### Supporting interfaces

| Interface | Action | Reason |
|-----------|--------|--------|
| `AbilityScores`, `AbilityKey` | KEEP | Core to build and resolver |
| `Feature` | REPLACE with `FeatureDef` + `ResolvedFeature` | New types use i18n IDs |
| `EquipmentItem` | REWORK for `character_items` table | Relational, not JSONB |
| `Spell` | KEEP for reference data | SpellGrant references by ID |
| `SavingThrow`, `Skill`, `Proficiencies` | REMOVE | Replaced by resolver output |

### `CharacterSummary`

Update to pick from character table's pre-calculated columns. No join needed for list views.

### `src/components/character-builder/types.ts` — CharacterData

REMOVE entirely. Replaced by `CharacterBuild` (mechanical state) + character record (identity/narrative), both accessed via `useCharacterContext()`.

---

## Hooks Layer

### `useBuilderAutosave`

Rewrite to save:
- Character table: identity, physical traits, narrative, pre-calculated fields
- Sequence 0 row: base_abilities, ability_method, creation choices
- Level rows: class_id, class_level, promoted choices, hp_roll, remaining choices

### `useCharacterMutations`

Update payload types. The `remove` path is unchanged. `create` may be absorbed by builder autosave.

### Query hooks (`useCharacters`, `useCharacter`)

- List views: query `characters` only (pre-calculated fields, no join)
- Detail views: query `characters` + `character_build_levels` + `character_items`, wrap in `CharacterProvider`

---

## Component Layer

### Character Builder (`src/pages/CharacterBuilder.tsx`)

The most significant refactor. Remove `CharacterData` state, wrap in `CharacterProvider`, all steps read from context.

### Builder Step Components

| Component | Current reads | New reads |
|-----------|--------------|-----------|
| `BasicsStep` | CharacterData.race, .class, .level | `character.race`, `build.appliedLevels` |
| `AbilitiesStep` | CharacterData.abilities, .abilityMethod | `build.baseAbilities`, `resolved.abilities` |
| `SkillsStep` | CharacterData.skills, class skillPool | `resolved.skills`, `resolved.pendingChoices` |
| `ProficienciesStep` | CharacterData.proficiencies | `resolved.toolProficiencies`, `resolved.languages`, pending choices |
| `EquipmentStep` | CharacterData.equipment | Pending equipment choices + `character_items` |
| `SpellsStep` | CharacterData.spells | `resolved.spellcasting`, pending choices |
| `BackstoryStep` | CharacterData personality fields | `character.personality_traits`, etc. (unchanged source) |

Key change: race and background selection updates the `character` record directly. Size is pre-populated from `RaceSource.defaultSize` when race is chosen.

### Character Sheet

Wrap in `CharacterProvider`. All mechanical display reads from `resolved`. Physical traits (size, height, weight, etc.) and narrative read from `character` directly.

### Character List/Cards

No change needed — reads from character table's pre-calculated columns.

---

## Utility Layer (`src/lib/dnd-helpers.ts`)

| Export | Action | Reason |
|--------|--------|--------|
| `DND_RACES`, `DND_CLASSES`, `DND_BACKGROUNDS` arrays | KEEP | Builder UI needs lists for dropdowns |
| `DND_RACE_GROUPS`, `DND_SKILLS`, `DND_ALIGNMENTS` | KEEP | UI display |
| `DND_RACE_NAMES` | KEEP | Name generation |
| ID types (`RaceId`, `ClassId`, `SkillId`, etc.) | KEEP | Used everywhere |
| `getAbilityModifier()`, `getProficiencyBonus()`, `getSpellSlots()` | KEEP | Used by resolver |
| `computeProficiencies()` | REMOVE | Replaced by resolver |
| `toggleToolProficiencyChoice()`, `toggleLanguageProficiencyChoice()` | REMOVE | Replaced by choice system |
| `EMPTY_PROFICIENCIES`, `Proficiencies` interface | REMOVE | Replaced by resolver output |
| `getBaseRaceId()` | KEEP | Name generation |

---

## Database Migration

```sql
-- Add new columns to characters
ALTER TABLE characters
  ADD COLUMN size text,
  ADD COLUMN age text,
  ADD COLUMN height text,
  ADD COLUMN weight text,
  ADD COLUMN eye_color text,
  ADD COLUMN hair_color text,
  ADD COLUMN skin_color text;

-- Remove columns from characters
ALTER TABLE characters
  DROP COLUMN IF EXISTS abilities,
  DROP COLUMN IF EXISTS saving_throws,
  DROP COLUMN IF EXISTS skills,
  DROP COLUMN IF EXISTS proficiencies,
  DROP COLUMN IF EXISTS features,
  DROP COLUMN IF EXISTS equipment,
  DROP COLUMN IF EXISTS spells,
  DROP COLUMN IF EXISTS hit_points_max,
  DROP COLUMN IF EXISTS hit_points_current,
  DROP COLUMN IF EXISTS hit_points_temp,
  DROP COLUMN IF EXISTS armor_class,
  DROP COLUMN IF EXISTS initiative_bonus,
  DROP COLUMN IF EXISTS proficiency_bonus,
  DROP COLUMN IF EXISTS speed,
  DROP COLUMN IF EXISTS experience_points,
  DROP COLUMN IF EXISTS is_npc;

-- Create new tables (see architecture doc for full DDL)
CREATE TABLE character_build_levels ( ... );
CREATE TABLE character_items ( ... );
```

After migration: `npm run supabase:types` to regenerate `src/types/supabase.ts`.

---

## i18n Additions

**`gamedata.json`**: `features.*` (name + description per feature), `damageTypes.*`, `subclasses.*`

**`common.json`**: provenance strings (`characterSheet.provenance.race`, `.class`, `.subclass`, `.background`, `.feat`), builder notices (`characterBuilder.sourceNotImplemented`, `.choiceRequired`), AC calculation labels.

---

## Work Items by Phase

### Phase 0 (Skeleton)
- [ ] All new type files
- [ ] Resolver stubs + source lookup stubs
- [ ] Zod schema + `reconstructBuild()`
- [ ] DB migration (new tables, drop old columns)
- [ ] Supabase types regenerated

### Phase 1 (Human Fighter L1 — Vertical Slice)
- [ ] `CharacterData` type removed
- [ ] `CharacterProvider` context created
- [ ] `CharacterBuilder.tsx` rewritten
- [ ] All 7 builder steps updated
- [ ] Character sheet reads from `ResolvedCharacter` + `character`
- [ ] `useBuilderAutosave` rewritten for new schema
- [ ] `CharacterSummary` updated
- [ ] `computeProficiencies()` removed
- [ ] New i18n keys
- [ ] Human + Fighter L1 + Soldier background source data

### Phase 2–8
- [ ] Progressive source data (tracked in Rollout Plan)
- [ ] New i18n keys per source
- [ ] Subclass picker, ASI allocator, feat selector UI
- [ ] Tests per phase