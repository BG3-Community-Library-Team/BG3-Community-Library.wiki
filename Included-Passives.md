## Racial Passives

### Skeleton Frame
`CL_SkeletonResistance`

**Boosts:**
- Resistance(Bludgeoning, Vulnerable)
- Resistance(Poison, Immune)

### Raven Queen's Blessing
`CL_Passive_RavenQueenBlessing`

**OnCast CL_Target_RavenQueenBlessing:**
- ApplyStatus(CL_STATUS_RAVEN_QUEEN_BLESSING, 100, 1)

### Keen Senses
`CL_KeenSenses`

**Boosts:**
- ProficiencyBonus(Skill, Preception)

### Ability Deterioration Variants

### Charisma Deterioration
`CL_AbilityDeterioration_Charisma`

**Boosts:**
- Ability(Charisma, -1)

### Constitution Deterioration
`CL_AbilityDeterioration_Constitution`

**Boosts:**
- Ability(Constitution, -1)

### Dexterity Deterioration
`CL_AbilityDeterioration_Dexterity`

**Boosts:**
- Ability(Dexterity, -1)

### Intelligence Deterioration
`CL_AbilityDeterioration_Intelligence`

**Boosts:**
- Ability(Intelligence, -1)

## Spell Passives

### Spell Strike
`CL_Passive_Spellstrike`

**On Attack:**
- Force(2.5)

## Other Passives

### Animal Understanding
`CL_Passive_Petpal`

**Boosts**:
- ApplyStatus(PETPAL,100,-1)

### Intangible Summon

**Boosts:**
- Tag(AI_IGNORED_TARGET)
- Invulnerable()
- IgnoreLeaveAttackRange()
- IncreaseMaxHP(990)
- AC(90)
- Resistance(Bludgeoning,Immune)
- Resistance(Slashing,Immune)
- Resistance(Piercing,Immune)
- Resistance(Acid,Immune)
- Resistance(Cold,Immune)
- Resistance(Fire,Immune)
- Resistance(Force,Immune)
- Resistance(Lightning,Immune)
- Resistance(Necrotic,Immune)
- Resistance(Poison,Immune)
- Resistance(Psychic,Immune)
- Resistance(Radiant,Immune)
- Resistance(Thunder,Immune)
- StatusImmunity(SG_Condition)
- StatusImmunity(SG_Blinded)
- StatusImmunity(SG_Charmed)
- StatusImmunity(SG_Cursed)
- StatusImmunity(SG_Disease)
- StatusImmunity(SG_Exhausted)
- StatusImmunity(SG_Frightened)
- StatusImmunity(SG_Incapacitated)
- StatusImmunity(SG_Invisible)
- StatusImmunity(SG_Poisoned)
- StatusImmunity(SG_Prone)
- StatusImmunity(SG_Restrained)
- StatusImmunity(SG_Stunned)
- StatusImmunity(SG_Unconscious)
- StatusImmunity(SG_Polymorph)
- StatusImmunity(SG_Paralyzed)
- StatusImmunity(SG_Petrified)
- StatusImmunity(SG_Drunk)
- StatusImmunity(SG_Sleeping)
- StatusImmunity(SG_CanBePickedUp)
- StatusImmunity(SG_Approaching)
- StatusImmunity(SG_Taunted)
- StatusImmunity(SG_Dominated)
- StatusImmunity(SG_Fleeing)
- StatusImmunity(SG_Confused)
- StatusImmunity(SG_Mad)"
