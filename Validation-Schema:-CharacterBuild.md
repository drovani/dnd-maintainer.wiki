> **Parent document**: [[Architecture Design: Source → Grant → Resolver|Architecture-Design:-Source-→-Grant-→-Resolver]]  
> **Purpose**: Zod validation schema for the reconstructed `CharacterBuild`, validation strategy, and error handling.  

---

## Strategy

The `CharacterBuild` is reconstructed in-memory from multiple DB tables (`characters` + `character_build_levels` + `character_items`). Validation happens at two points:

1. **After reconstruction** (on read): Defense against corrupt DB data, missing rows, or orphaned choices. A validation failure surfaces a clear error to the user.

2. **Before deconstruction** (on write): Catches programming errors in the save path before they reach the database. A validation failure here is a bug.

---

## Schema Definition

### File: `src/lib/schemas/character-build.ts`

```typescript
import { z } from 'zod'

const AbilityKeySchema = z.enum(['str', 'dex', 'con', 'int', 'wis', 'cha'])

const AbilityScoresSchema = z.object({
  str: z.number().int().min(1).max(30),
  dex: z.number().int().min(1).max(30),
  con: z.number().int().min(1).max(30),
  int: z.number().int().min(1).max(30),
  wis: z.number().int().min(1).max(30),
  cha: z.number().int().min(1).max(30),
})

const AbilityMethodSchema = z.enum(['standard-array', 'point-buy', 'rolling'])

const AppliedLevelSchema = z.object({
  classId: z.string().min(1),
  classLevel: z.number().int().min(1).max(20),
})

// --- Choice decisions ---

const AbilityChoiceDecisionSchema = z.object({
  type: z.literal('ability-choice'),
  abilities: z.array(AbilityKeySchema).min(1).max(6),
})

const SkillChoiceDecisionSchema = z.object({
  type: z.literal('skill-choice'),
  skills: z.array(z.string().min(1)).min(1),
})

const ToolChoiceDecisionSchema = z.object({
  type: z.literal('tool-choice'),
  tools: z.array(z.string().min(1)).min(1),
})

const LanguageChoiceDecisionSchema = z.object({
  type: z.literal('language-choice'),
  languages: z.array(z.string().min(1)).min(1),
})

const ExpertiseChoiceDecisionSchema = z.object({
  type: z.literal('expertise-choice'),
  skills: z.array(z.string().min(1)).min(1),
})

const AsiDecisionSchema = z.object({
  type: z.literal('asi'),
  allocation: z.record(AbilityKeySchema, z.number().int().min(0).max(2)),
})

const SubclassDecisionSchema = z.object({
  type: z.literal('subclass'),
  subclassId: z.string().min(1),
})

const EquipmentChoiceDecisionSchema = z.object({
  type: z.literal('equipment-choice'),
  optionIndex: z.number().int().min(0),
})

const ChoiceDecisionSchema = z.discriminatedUnion('type', [
  AbilityChoiceDecisionSchema,
  SkillChoiceDecisionSchema,
  ToolChoiceDecisionSchema,
  LanguageChoiceDecisionSchema,
  ExpertiseChoiceDecisionSchema,
  AsiDecisionSchema,
  SubclassDecisionSchema,
  EquipmentChoiceDecisionSchema,
])

// --- Top-level CharacterBuild ---

export const CharacterBuildSchema = z.object({
  raceId: z.string().min(1),
  backgroundId: z.string().min(1),
  baseAbilities: AbilityScoresSchema,
  abilityMethod: AbilityMethodSchema,
  appliedLevels: z.array(AppliedLevelSchema).max(20),
  choices: z.record(z.string(), ChoiceDecisionSchema),
  feats: z.array(z.string()),
  activeItems: z.array(z.string()),
  hpRolls: z.array(z.number().int().min(1).nullable()),
})

export type ValidatedCharacterBuild = z.infer<typeof CharacterBuildSchema>

// --- Strict schema with cross-field validation ---

export const CharacterBuildSchemaStrict = CharacterBuildSchema
  .refine(
    (build) => build.hpRolls.length === build.appliedLevels.length,
    { message: 'hpRolls length must match appliedLevels length' }
  )
  .refine(
    (build) => {
      const levelCounts: Record<string, number> = {}
      for (const level of build.appliedLevels) {
        const expected = (levelCounts[level.classId] ?? 0) + 1
        if (level.classLevel !== expected) return false
        levelCounts[level.classId] = expected
      }
      return true
    },
    { message: 'appliedLevels must have sequential classLevel per classId' }
  )
  .refine(
    (build) => build.hpRolls.length === 0 || build.hpRolls[0] === null,
    { message: 'hpRolls[0] must be null (level 1 always uses max die)' }
  )

export { AbilityScoresSchema, AppliedLevelSchema, ChoiceDecisionSchema }
```

---

## Usage

### After reconstruction (read path)

```typescript
// In CharacterProvider, after loading from DB
const rawBuild = reconstructBuild(character, rows, equippedItems)

const validated = CharacterBuildSchema.safeParse(rawBuild)
if (!validated.success) {
  console.error('Build reconstruction produced invalid data:', validated.error.issues)
  // Show error state to user — don't pass to resolver
  return
}

const build = validated.data
```

### Before save (write path)

```typescript
// In autosave, before deconstructing to DB rows
const validated = CharacterBuildSchemaStrict.safeParse(build)
if (!validated.success) {
  console.error('Build validation failed before save:', validated.error.issues)
  // This is a programming error — don't write to DB
  return
}
```

---

## Error Handling UX

**On write failure**: Toast error ("Failed to save — invalid build data"). User's in-memory state preserved for retry.

**On read failure**: Dedicated error state on the character detail view. Character still appears in list views (pre-calculated fields on the character table are fine). Clicking into detail shows the error with guidance to recreate.

---

## Testing

```typescript
describe('CharacterBuildSchema', () => {
  const validBuild = {
    raceId: 'human',
    backgroundId: 'soldier',
    baseAbilities: { str: 15, dex: 14, con: 13, int: 12, wis: 10, cha: 8 },
    abilityMethod: 'standard-array' as const,
    appliedLevels: [{ classId: 'fighter', classLevel: 1 }],
    choices: {
      'fighter-1-skill-choice': { type: 'skill-choice' as const, skills: ['athletics', 'perception'] },
    },
    feats: [],
    activeItems: [],
    hpRolls: [null],
  }

  it('accepts a valid build', () => {
    expect(CharacterBuildSchema.safeParse(validBuild).success).toBe(true)
  })

  it('rejects abilities outside 1-30', () => {
    const bad = { ...validBuild, baseAbilities: { ...validBuild.baseAbilities, str: 0 } }
    expect(CharacterBuildSchema.safeParse(bad).success).toBe(false)
  })

  it('rejects empty raceId', () => {
    expect(CharacterBuildSchema.safeParse({ ...validBuild, raceId: '' }).success).toBe(false)
  })

  it('accepts empty build (fresh character)', () => {
    const fresh = { ...validBuild, appliedLevels: [], hpRolls: [], choices: {} }
    expect(CharacterBuildSchema.safeParse(fresh).success).toBe(true)
  })
})

describe('CharacterBuildSchemaStrict', () => {
  it('rejects mismatched hpRolls and appliedLevels lengths', () => {
    const bad = {
      raceId: 'human', backgroundId: 'soldier',
      baseAbilities: { str: 10, dex: 10, con: 10, int: 10, wis: 10, cha: 10 },
      abilityMethod: 'standard-array',
      appliedLevels: [{ classId: 'fighter', classLevel: 1 }],
      choices: {}, feats: [], activeItems: [],
      hpRolls: [],  // should be length 1
    }
    expect(CharacterBuildSchemaStrict.safeParse(bad).success).toBe(false)
  })

  it('rejects non-null hpRolls[0]', () => {
    const bad = {
      raceId: 'human', backgroundId: 'soldier',
      baseAbilities: { str: 10, dex: 10, con: 10, int: 10, wis: 10, cha: 10 },
      abilityMethod: 'standard-array',
      appliedLevels: [{ classId: 'fighter', classLevel: 1 }],
      choices: {}, feats: [], activeItems: [],
      hpRolls: [8],  // should be null
    }
    expect(CharacterBuildSchemaStrict.safeParse(bad).success).toBe(false)
  })

  it('rejects non-sequential classLevels', () => {
    const bad = {
      raceId: 'human', backgroundId: 'soldier',
      baseAbilities: { str: 10, dex: 10, con: 10, int: 10, wis: 10, cha: 10 },
      abilityMethod: 'standard-array',
      appliedLevels: [
        { classId: 'fighter', classLevel: 1 },
        { classId: 'fighter', classLevel: 3 },  // skipped 2
      ],
      choices: {}, feats: [], activeItems: [],
      hpRolls: [null, null],
    }
    expect(CharacterBuildSchemaStrict.safeParse(bad).success).toBe(false)
  })
})
```

---

## Dependencies

```bash
npm install zod
```

Zod is already a transitive dependency via `shadcn` but should be declared as a direct dependency.