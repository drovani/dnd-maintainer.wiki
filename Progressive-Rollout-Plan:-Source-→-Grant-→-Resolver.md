> **Parent document**: [[Architecture Design: Source → Grant → Resolver|Architecture-Design:-Source-→-Grant-→-Resolver]]  
> **Scope**: PHB races, classes (all 20 levels), backgrounds, and feats  

---

## Guiding Principles

1. **Each phase produces a working system.** No phase leaves the app in a broken state.
2. **Type system first, data second.** Types and resolver framework built before any source data.
3. **Vertical slice before horizontal breadth.** Phase 1 implements one race + one class through the entire stack.
4. **Graceful degradation.** Lookup functions return `undefined` for unimplemented sources. UI shows notices, not crashes.
5. **Tests accompany every phase.** Resolver is pure — ideal for example-based and property-based testing.

---

## Phase 0 — Skeleton

**Goal**: All new types compile. Resolver returns default output for empty input. DB schema migrated.

### Deliverables

**Types**:
- `src/types/grants.ts` — full Grant union (no SizeGrant)
- `src/types/sources.ts` — SourceTag, GrantBundle, all Source interfaces, FeatPrerequisite
- `src/types/choices.ts` — CharacterBuild, AppliedLevel, ChoiceDecision, ChoiceKey
- `src/types/resolved.ts` — ResolvedCharacter (no size), Sourced<T>, PendingChoice, ResolvedArmorClass

**Resolver stubs**:
- `src/lib/resolver/index.ts` — `resolveCharacter` entry point (stub)
- `src/lib/resolver/abilities.ts`, `proficiencies.ts`, `features.ts`, `combat.ts`, `spellcasting.ts`, `helpers.ts` — stubs

**Source stubs**:
- `src/lib/sources/index.ts` — `collectBundles` (returns []), lookup functions (return undefined)
- `src/lib/sources/races.ts`, `classes.ts`, `subclasses.ts`, `backgrounds.ts`, `feats.ts`, `items.ts` — empty arrays

**Infrastructure**:
- `src/lib/build-reconstruction.ts` — `reconstructBuild()` function
- `src/lib/schemas/character-build.ts` — Zod schema
- `src/hooks/useResolvedCharacter.ts` — useMemo bridge

**DB migration**:
- Drop old flat columns from `characters` (abilities, skills, proficiencies, features, equipment, spells, hit_points_max, hit_points_current, hit_points_temp, armor_class, initiative_bonus, proficiency_bonus, speed, experience_points, is_npc)
- Add physical trait columns to `characters` (size, age, height, weight, eye_color, hair_color, skin_color)
- Create `character_build_levels` table with sequence 0/1+ constraints, soft delete, partial index
- Create `character_items` table
- Regenerate Supabase types

### Acceptance Criteria

- [x] `npm run build` passes with zero type errors
- [x] `resolveCharacter({ baseAbilities: DEFAULT, level: 0, bundles: [], choices: {}, hpRolls: [] })` returns a valid `ResolvedCharacter` with sensible defaults
- [x] `reconstructBuild()` assembles a `CharacterBuild` from a character record + rows
- [x] `collectBundles` with unimplemented sources returns empty array (no crash)
- [x] Zod schema validates a minimal build and rejects malformed input
- [x] DB migration applies cleanly on `npm run supabase:reset`

### Notes

This phase intentionally does NOT touch UI components. The builder and sheet will be temporarily broken (they reference removed DB columns). Phase 1 reconnects them.

---

## Phase 1 — Human Fighter Level 1 (Full Vertical Slice)

**Goal**: A player can create a Human Fighter (level 1) through the builder, see all resolved stats on the character sheet, and save/load the character.

### Why Human + Fighter

- **Human** is the simplest race: flat +1 to all abilities, no choices, no racial features. Exercises `AbilityBonusGrant`, `SpeedGrant` (set), `ProficiencyGrant` (languages). Size (`medium`) is pre-populated on the character record from `RaceSource.defaultSize`.
- **Fighter** is the most grant-diverse level 1 class: heavy/medium/light armor + shields, all weapons, two saving throws, skill choice from 8 options, Fighting Style feature, Second Wind feature, d10 hit die, `ArmorClassGrant` (armored mode).

### Deliverables

**Source Data**:
- `RACE_SOURCES` entry for `'human'` (with `defaultSize: 'medium'`, `defaultSpeed: 30`)
- `CLASS_SOURCES` entry for `'fighter'` (level 1 only, levels 2-20 as empty `{ grants: [] }`)
- `BACKGROUND_SOURCES` entry for `'soldier'` with skill proficiencies + languages

**Resolver Implementation**:
- `abilities.ts` — resolves AbilityBonusGrant (summing per ability, capping at 20)
- `proficiencies.ts` — resolves ProficiencyGrant (set union) and ProficiencyChoiceGrant (PendingChoice)
- `features.ts` — resolves FeatureGrant (append with provenance)
- `combat.ts` — resolveHp (level 1 = max die + conMod + hpBonus), resolveSpeed (set), resolveAc (armored)
- `helpers.ts` — collectGrantsByType fully implemented

**React Layer**:
- `CharacterProvider` context (wraps builder and sheet)
- Updated `CharacterBuilder` page — reads from `useCharacterContext()`
- Updated character sheet — reads `resolved` for mechanics, `character` for identity/physical
- Generic `<ChoicePicker>` component for PendingChoices (Fighter skill selection)
- `useBuilderAutosave` rewritten for new schema (writes character table + build level rows)

**Save path**:
- Builder creates character record (name, race, background, size, campaign_id)
- Inserts sequence 0 row (base_abilities, ability_method, creation choices)
- Inserts sequence 1 row (fighter, class_level 1, hp_roll: null)
- Updates character pre-calculated fields (class, level, HP, AC, speed, prof bonus)

### Acceptance Criteria

- [x] Create Human Fighter → character saved with correct table structure
- [x] Character record has: race='human', size='medium', background='soldier'
- [x] Sequence 0 row has: base_abilities, ability_method, creation choices
- [x] Sequence 1 row has: class_id='fighter', class_level=1, hp_roll=null
- [x] Character sheet displays: all 6 ability scores with +1 racial bonus + correct modifiers
- [x] Character sheet displays: size 'Medium' (from character record, not resolver)
- [x] Character sheet displays: Fighter proficiencies (armor, weapons, saving throws)
- [x] Builder presents skill choice (pick 2 from Fighter's list) → choice persists
- [x] HP max = 10 (d10 max) + CON modifier
- [x] Speed = 30 ft (from Human SpeedGrant)
- [x] AC displays armored calculation (10 + DEX mod)
- [x] Proficiency bonus = +2 (level 1)
- [x] Features list: Fighting Style + Second Wind with "Fighter Level 1" provenance
- [x] Character list view works (pre-calculated columns populated)
- [x] Resolver tests: Human Fighter L1 with all valid choices → complete ResolvedCharacter

---

## Phase 2 — Fighter Levels 2–5 + Champion Subclass

**Goal**: Level-up flow works. Subclass selection and grant injection work. ASI works. Soft delete for level-down works.

### Deliverables

**Source Data**:
- Fighter levels 2–5 grants (Action Surge, Subclass, ASI, Extra Attack)
- Champion subclass (Improved Critical at level 3)

**Resolver**:
- Subclass grant injection in `collectBundles`
- ASI resolution (lookup choice → apply as ability bonuses, or emit PendingChoice)
- `getSubclassSource` lookup function

**UI**:
- Level-up action: INSERT new sequence row, UPDATE character pre-calculated fields
- Level-down action: soft-delete latest row (SET deleted_at), recalculate
- Clone-or-overwrite flow when soft-deleted row conflicts with new level
- Subclass picker (PendingChoice type 'subclass') → writes to `subclass_id` column
- ASI allocator (PendingChoice type 'asi') → writes to `asi_allocation` column
- HP roll/average choice per level-up

### Acceptance Criteria

- [ ] Level up 1→2: Action Surge appears, new row inserted at sequence 2
- [ ] Level up 2→3: subclass PendingChoice, select Champion → Improved Critical, `subclass_id` column populated
- [ ] Level up 3→4: ASI PendingChoice, allocate → `asi_allocation` column populated, ability scores update
- [ ] Level up 4→5: Extra Attack, proficiency bonus still +2
- [ ] Level down 5→4: sequence 5 row soft-deleted (`deleted_at` set), Extra Attack disappears
- [ ] Level down 3→2: subclass features disappear, subclass choice preserved on soft-deleted row
- [ ] Undo level-down: restore soft-deleted row, features return
- [ ] HP per-level breakdown: correct values (max at L1, rolled/average at L2-5)
- [ ] Conflict flow: level down then level up different class → overwrite or clone dialog

---

## Phase 3 — Half-Elf

**Goal**: Validate `AbilityChoiceGrant` with `excludeFixed: true`.

### Deliverables

- `RACE_SOURCES` entry for `'halfelf'`: +2 CHA (fixed), +1 to two chosen (excludeFixed), Darkvision, Fey Ancestry, Skill Versatility (2 any skills), extra language choice
- `defaultSize: 'medium'` on the race source

### Acceptance Criteria

- [ ] Builder shows ability choice picker: pick 2 abilities, CHA excluded
- [ ] Choosing STR and WIS → abilities = base + 2 CHA + 1 STR + 1 WIS
- [ ] Changing race from Half-Elf to Human → orphaned choices cleared, size updates to Human default
- [ ] Skill Versatility: pick any 2 → proficient with "Half-Elf" provenance
- [ ] Language choice picker (pick 1)
- [ ] Darkvision and Fey Ancestry features with "Half-Elf" provenance

---

## Phase 4 — Wizard Level 1

**Goal**: First spellcasting class. Validates spellcasting sub-resolver.

### Deliverables

- `CLASS_SOURCES` entry for `'wizard'` (level 1: d6, INT full caster, 3 cantrips, specific weapons, no armor)
- Stub spell list (cantrip and level 1 spell IDs)

### Acceptance Criteria

- [ ] Human Wizard L1: HP max = 6 + CON mod
- [ ] Spell save DC = 8 + 2 + INT mod
- [ ] Spell attack bonus = 2 + INT mod
- [ ] 3 cantrips, 2 first-level spell slots
- [ ] AC = 10 + DEX (no armor proficiency)

---

## Phase 5 — Remaining PHB Races

All PHB races with complete source definitions. See architecture doc for full list.

### Acceptance Criteria per race

- [ ] Correct ability bonuses, speed, languages, features, proficiencies
- [ ] Races with spells (High Elf, Drow, Gnome, Tiefling) appear correctly
- [ ] Small races (Halfling, Gnome) have `defaultSize: 'small'`, pre-populated on character
- [ ] Races with weapon proficiencies (Dwarf, Elf) resolve correctly
- [ ] Dwarven Toughness adds +1 HP per level
- [ ] All provenance tags correct

---

## Phase 6 — Remaining PHB Classes (Level 1)

All 12 PHB classes with level 1 source definitions.

### Key validations per class

| Class | New pattern validated |
|-------|---------------------|
| Barbarian | Unarmored Defense (barbarian), d12 |
| Rogue | SkillExpertiseGrant, 4-skill choice |
| Bard | from: null (any skill), tool choices |
| Cleric | SubclassGrant at level 1 |
| Warlock | pactMagic: true |
| Monk | Unarmored Defense (monk), no armor |

---

## Phase 7 — All Classes Levels 2–20

Complete class progression. Largest data-entry phase. Each class independent, can be parallelized.

### First subclass per class

| Class | First Subclass | Reason |
|-------|---------------|--------|
| Barbarian | Berserker | Simple, no spellcasting |
| Bard | College of Lore | Bonus skills |
| Cleric | Life Domain | Heavy armor + healing |
| Druid | Circle of the Land | Bonus spells |
| Fighter | Champion | Done in Phase 2 |
| Monk | Way of the Open Hand | Simple features |
| Paladin | Oath of Devotion | Bonus spells + features |
| Ranger | Hunter | Simple damage features |
| Rogue | Thief | Simple features |
| Sorcerer | Draconic Bloodline | HP + AC bonus |
| Warlock | The Fiend | Bonus HP + fire features |
| Wizard | School of Evocation | Simple modifications |

---

## Phase 8 — Backgrounds + Feats

### Backgrounds

All 13 PHB backgrounds. Each provides 2 skill proficiencies, tool/language proficiencies, a feature, and starting equipment.

### Feats

Implement `checkPrerequisites()` function. Priority feats: Alert, Great Weapon Master, Sharpshooter, Sentinel, War Caster, Lucky, Resilient, Tough, Crossbow Expert, Polearm Master.

---

## Testing Strategy

### Property-based invariants (any valid CharacterBuild)

```
P1: ability.total = base + sum(bonuses), capped at 20
P2: every granted proficiency appears exactly once in resolved set
P3: pendingChoices decrease as choices are added
P4: hp.max = sum(perLevelBreakdown[i].total)
P5: proficiencyBonus = floor((level - 1) / 4) + 2
P6: every SourceTag references a source in the build
P7: resolveCharacter is deterministic
P8: resolveCharacter is pure (no side effects)
P9: reconstructBuild → resolveCharacter produces same output regardless of row insertion order
```

### Per-phase: unit tests for sub-resolvers, integration tests for full resolution, regression tests.

---

## Data Entry Tracking

### Races

| Race | Phase | Status |
|------|-------|--------|
| Human | 1 | Complete |
| Half-Elf | 3 | |
| Dragonborn | 5 | |
| Dwarf (Hill) | 5 | |
| Dwarf (Mountain) | 5 | |
| Elf (High) | 5 | |
| Elf (Wood) | 5 | |
| Elf (Dark) | 5 | |
| Gnome (Forest) | 5 | |
| Gnome (Rock) | 5 | |
| Half-Orc | 5 | |
| Halfling (Lightfoot) | 5 | |
| Halfling (Stout) | 5 | |
| Tiefling | 5 | |

### Classes (Level 1)

| Class | Phase | Status |
|-------|-------|--------|
| Fighter | 1 | Complete |
| Wizard | 4 | |
| Barbarian | 6 | |
| Bard | 6 | |
| Cleric | 6 | |
| Druid | 6 | |
| Monk | 6 | |
| Paladin | 6 | |
| Ranger | 6 | |
| Rogue | 6 | |
| Sorcerer | 6 | |
| Warlock | 6 | |

### Classes (Full 1-20)

| Class | Phase | First Subclass | Status |
|-------|-------|---------------|--------|
| Fighter | 2+7 | Champion | In Progress (L1 complete) |
| Wizard | 7 | Evocation | |
| Barbarian | 7 | Berserker | |
| Bard | 7 | Lore | |
| Cleric | 7 | Life | |
| Druid | 7 | Land | |
| Monk | 7 | Open Hand | |
| Paladin | 7 | Devotion | |
| Ranger | 7 | Hunter | |
| Rogue | 7 | Thief | |
| Sorcerer | 7 | Draconic | |
| Warlock | 7 | Fiend | |

### Backgrounds

| Background | Phase | Status |
|-----------|-------|--------|
| Soldier | 1 | Complete |
| Acolyte | 8 | |
| Charlatan | 8 | |
| Criminal | 8 | |
| Entertainer | 8 | |
| Folk Hero | 8 | |
| Guild Artisan | 8 | |
| Hermit | 8 | |
| Noble | 8 | |
| Outlander | 8 | |
| Sage | 8 | |
| Sailor | 8 | |
| Urchin | 8 | |