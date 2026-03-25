> **Parent document**: [[Architecture Design: Source → Grant → Resolver|Architecture-Design:-Source-→-Grant-→-Resolver]]  
> **Purpose**: Design the React context layer that bridges the relational data model to UI components.  

---

## Problem

The data model spans three sources: the `characters` table (identity, physical traits, narrative), `character_build_levels` rows (mechanical decisions), and `character_items` (equipment). UI components need different slices:

- **Display components** read from `ResolvedCharacter` (computed values)
- **Identity components** read from the character record (name, race, size, backstory)
- **Editing components** mutate build level rows or the character record
- **Choice components** read from `ResolvedCharacter.pendingChoices` and write to build rows

A shared context avoids threading all three data sources through multiple layers of props.

---

## Design

### Context shape

```typescript
// src/hooks/useCharacterContext.tsx

interface CharacterRecord {
  id: string
  campaignId: string
  name: string
  playerName: string | null
  characterType: 'pc' | 'npc'
  race: RaceId | null
  background: BackgroundId | null
  alignment: AlignmentId | null
  gender: DndGender | null
  portraitUrl: string | null
  // Physical traits
  size: SizeId | null
  age: string | null
  height: string | null
  weight: string | null
  eyeColor: string | null
  hairColor: string | null
  skinColor: string | null
  // Narrative
  personalityTraits: string | null
  ideals: string | null
  bonds: string | null
  flaws: string | null
  appearance: string | null
  backstory: string | null
  notes: string | null
  // Status
  status: 'draft' | 'ready'
}

interface CharacterContextValue {
  /** The character record (identity, physical traits, narrative) */
  character: CharacterRecord

  /** The reconstructed build (mechanical state — input to resolver) */
  build: CharacterBuild

  /** The computed character (derived from build — never stored) */
  resolved: ResolvedCharacter

  /** Update character record fields (race, name, backstory, etc.) */
  updateCharacter: (fields: Partial<CharacterRecord>) => void

  /** Update the creation row (sequence 0) — base abilities, ability method */
  updateCreation: (fields: { baseAbilities?: AbilityScores; abilityMethod?: string }) => void

  /** Store a player's choice for a specific grant key */
  makeChoice: (key: ChoiceKey, decision: ChoiceDecision) => void

  /** Remove a stored choice */
  clearChoice: (key: ChoiceKey) => void

  /** Add a level in the specified class */
  levelUp: (classId: ClassId, hpRoll: number | null) => void

  /** Soft-delete the most recent level */
  levelDown: () => void

  /** Whether anything has been modified since last save */
  isDirty: boolean

  /** Mark as saved (resets isDirty) */
  markSaved: () => void
}
```

### Key design decisions

**Race and background are character-level concerns.** When the player picks a race in the builder, that updates `character.race`, which triggers `reconstructBuild()` to use the new race ID, which triggers the resolver to emit new grants and pending choices. The build level rows don't change — only the character record does. This means changing race automatically invalidates creation-row choices that no longer apply (e.g., Half-Elf ability picks when switching to Human). The UI should detect orphaned choices and prompt the player to re-make them.

**Size is pre-populated but editable.** When race changes, the provider reads `RaceSource.defaultSize` and sets `character.size` automatically. The player can override it (some campaigns allow size variations). Size doesn't feed into the resolver — it's read directly from `character.size` by display components.

**The provider owns three state slices:**
1. `characterState` — the character record fields
2. `buildRows` — the array of build level rows (sequence 0 + level rows)
3. `equippedItems` — item IDs from `character_items` where `equipped = true`

The `build` and `resolved` values are derived (via `reconstructBuild` + `resolveCharacter`) and memoized.

### Provider implementation sketch

```typescript
export function CharacterProvider({
  initialCharacter,
  initialRows,
  initialEquippedItems,
  children,
}: CharacterProviderProps) {
  const [character, setCharacter] = useState(initialCharacter)
  const [rows, setRows] = useState(initialRows)
  const [equippedItems, setEquippedItems] = useState(initialEquippedItems)
  const [isDirty, setIsDirty] = useState(false)

  // Reconstruct + resolve (memoized)
  const build = useMemo(
    () => reconstructBuild(
      { race: character.race!, background: character.background! },
      rows.filter(r => !r.deletedAt),
      equippedItems,
    ),
    [character.race, character.background, rows, equippedItems],
  )

  const resolved = useMemo(
    () => resolveCharacter({
      baseAbilities: build.baseAbilities,
      level: build.appliedLevels.length,
      bundles: collectBundles(build),
      choices: build.choices,
      hpRolls: build.hpRolls,
    }),
    [build],
  )

  const updateCharacter = useCallback((fields: Partial<CharacterRecord>) => {
    setCharacter(prev => ({ ...prev, ...fields }))

    // Auto-populate size when race changes
    if (fields.race) {
      const raceSource = getRaceSource(fields.race as RaceId)
      if (raceSource) {
        setCharacter(prev => ({ ...prev, size: raceSource.defaultSize }))
      }
    }

    setIsDirty(true)
  }, [])

  const updateCreation = useCallback((fields) => {
    setRows(prev => prev.map(row =>
      row.sequence === 0
        ? { ...row, ...fields }
        : row
    ))
    setIsDirty(true)
  }, [])

  const makeChoice = useCallback((key: ChoiceKey, decision: ChoiceDecision) => {
    // Determine which row owns this choice key
    // Creation-time choices go on sequence 0; level choices go on the appropriate level row
    setRows(prev => prev.map(row => {
      if (shouldChoiceGoOnRow(key, row)) {
        return {
          ...row,
          // Promoted columns
          ...(decision.type === 'subclass' ? { subclass_id: decision.subclassId } : {}),
          ...(decision.type === 'asi' ? { asi_allocation: decision.allocation } : {}),
          // Catch-all JSONB
          choices: { ...row.choices, [key]: decision },
        }
      }
      return row
    }))
    setIsDirty(true)
  }, [])

  const levelUp = useCallback((classId: ClassId, hpRoll: number | null) => {
    setRows(prev => {
      const classLevels = prev
        .filter(r => r.sequence > 0 && !r.deletedAt && r.class_id === classId)
        .length
      const newSequence = prev.filter(r => !r.deletedAt).length // includes seq 0
      return [...prev, {
        id: crypto.randomUUID(),
        character_id: character.id,
        sequence: newSequence,
        class_id: classId,
        class_level: classLevels + 1,
        hp_roll: hpRoll,
        choices: {},
        deletedAt: null,
        // other fields null
      }]
    })
    setIsDirty(true)
  }, [character.id])

  const levelDown = useCallback(() => {
    setRows(prev => {
      const activeRows = prev.filter(r => !r.deletedAt)
      const lastLevel = activeRows.filter(r => r.sequence > 0).pop()
      if (!lastLevel) return prev
      return prev.map(r =>
        r.id === lastLevel.id
          ? { ...r, deletedAt: new Date().toISOString() }
          : r
      )
    })
    setIsDirty(true)
  }, [])

  // ... markSaved, context value assembly
}
```

---

## Autosave Integration

The autosave watches `isDirty` and debounces saves. The save path writes to multiple tables:

```typescript
async function save() {
  // 1. Validate the reconstructed build
  const validated = CharacterBuildSchemaStrict.safeParse(build)
  if (!validated.success) { /* log and skip */ return }

  // 2. Compute pre-calculated fields
  const preCalced = {
    class: computeClassString(build.appliedLevels),  // "fighter" or "fighter-druid"
    subclass: findPrimarySubclass(rows),
    level: build.appliedLevels.length,
    hit_points_max: resolved.hitPoints.max,
    armor_class: resolved.armorClass.effective,
    speed: resolved.speed['walk']?.value ?? 30,
    proficiency_bonus: resolved.proficiencyBonus,
  }

  // 3. Update character record
  await supabase.from('characters').update({
    ...characterFields,
    ...preCalced,
  }).eq('id', character.id)

  // 4. Upsert build level rows
  for (const row of modifiedRows) {
    if (row.id) {
      await supabase.from('character_build_levels').upsert(row)
    } else {
      await supabase.from('character_build_levels').insert(row)
    }
  }

  markSaved()
}
```

---

## Usage Patterns

### Builder: race selection

```tsx
function BasicsStep() {
  const { character, updateCharacter } = useCharacterContext()

  return (
    <RaceSelector
      value={character.race}
      onChange={(raceId) => updateCharacter({ race: raceId })}
      // Size auto-populated by provider when race changes
    />
  )
}
```

### Builder: ability scores

```tsx
function AbilitiesStep() {
  const { build, resolved, updateCreation } = useCharacterContext()

  return (
    <>
      {ABILITY_KEYS.map(key => (
        <AbilityRow
          key={key}
          ability={key}
          base={build.baseAbilities[key]}
          total={resolved.abilities[key].total}
          modifier={resolved.abilities[key].modifier}
          bonuses={resolved.abilities[key].bonuses}
          onBaseChange={(v) => updateCreation({
            baseAbilities: { ...build.baseAbilities, [key]: v }
          })}
        />
      ))}
    </>
  )
}
```

### Sheet: physical traits (read from character, not resolver)

```tsx
function PhysicalTraits() {
  const { character } = useCharacterContext()

  return (
    <dl>
      <dt>Size</dt><dd>{character.size}</dd>
      <dt>Height</dt><dd>{character.height}</dd>
      <dt>Weight</dt><dd>{character.weight}</dd>
    </dl>
  )
}
```

### Sheet: computed values (read from resolver)

```tsx
function AbilityScorePanel() {
  const { resolved } = useCharacterContext()

  return (
    <>
      {ABILITY_KEYS.map(key => (
        <AbilityDisplay
          key={key}
          ability={key}
          total={resolved.abilities[key].total}
          modifier={resolved.abilities[key].modifier}
          bonuses={resolved.abilities[key].bonuses}
        />
      ))}
    </>
  )
}
```

---

## Open Questions

1. **Orphaned choices on race/background change.** When race changes, creation-row choices that belonged to the old race become invalid. The resolver should treat them as new PendingChoices (the choice key no longer matches any grant, so the choice is ignored; the new race's grants emit fresh PendingChoices). But the stale choice data lingers in the creation row's JSONB. Should the provider proactively clean up orphaned choices, or let them sit harmlessly?

2. **Read-only variant.** The character sheet doesn't need mutation helpers. A `ReadOnlyCharacterProvider` could skip `useState` and derive everything from the DB query. Recommend starting with the unified provider and splitting later if needed.

3. **Narrative fields save path.** Narrative fields (backstory, personality, etc.) live on the character record and have a different edit cadence than build mechanics. They could share the same autosave debounce or have their own. Recommend sharing for simplicity.