# Included Scripts

## Helpers

### `CL_ApplyEquipmentPactStatus`
***Introduced:*** Unreleased, targeted for 2.0.4.3
***Parameters***: 

- `weapon` - `mainHand`, `offHand`, `rangedMainHand`, `rangedOffHand`. Defaults to `mainHand`
- `attribute` - Optional. String representation of Attribute, in all caps. Valid options: `'STR'`, `'DEX'`, `'CON'`, `'INT'`, `'WIS'`, `'CHA'`. Defaults to `'CHA'`.
- `chance` - Optional. Percentage, 0-100. Defaults to `100`.
- `duration` - Optional. Number, indicated amount of rounds for effect to be active. Defaults to `-1` (Indefinite)

Applies the specific Pact Status to the weapon in the specified position.

Example uses:
-   `CL_ApplyEquipmentPactStatus(mainHand, 'CL_PACT_BLADE_WIS', 100, -1)`
Applies CL_PACT_BLADE_WIS to the Main Hand Weapon Indefinitely, 100% chance.

---

### `CL_ApplyEquipmentStatusBulk`
***Introduced:*** Unreleased, targeted for 2.0.4.3
***Parameters***: 

- `weapons` - Required. List of weapon positions: `mainHand`, `offHand`, `rangedMainHand`, `rangedOffHand`. Defaults to `mainHand`
- `statuses` - Required. String ID of specific statuses.
- `chances` - Optional. Percentage, 0-100. Defaults to `100`.
- `durations` - Optional. Number, indicated amount of rounds for effect to be active. Defaults to `-1` (Indefinite)

Parameters will repeat their last or default value until all statuses are set. Applies the specific Pact Status to the weapon in the specified position.

***Example Usage:***
-   `CL_ApplyEquipmentStatusBulk({mainHand, rangedMainHand}, {'PACT_BLADE', 'CL_STATUS_BRAVERY'}, {100, 55}, {-1, 3})`
Applies PACT_BLADE to the Main Hand Weapon Indefinitely, 100% chance. Applies CL_STATUS_BRAVERY to the Ranged Main Hand Weapon for 3 turns, 55% to succeed.
-   `CL_ApplyEquipmentStatusBulk({mainHand}, {'CL_CHILLED', 'CL_STATUS_BRAVERY', 'CL_STATUS_SPELLSTRIKE'}, {100, 55})`
Applies CL_CHILLED to the Main Hand Weapon Indefinitely, 100% chance. Applies CL_STATUS_BRAVERY and CL_STATUS_SPELLSTRIKE to the Main Hand Weapon Indefinitely, 55% chance.

---

### `CL_ApplyStatusBulk`
***Introduced:*** Unreleased, targeted for 2.0.4.3
***Parameters***: 

- `statuses` - Required. String ID of specific statuses.
- `targets` - Optional. List of targets to apply statuses to. Defaults to `context.Source`.
- `chances` - Optional. Percentage, 0-100. Defaults to `100`.
- `durations` - Optional. Number, indicated amount of rounds for effect to be active. Defaults to `-1` (Indefinite)

Parameters will repeat their last or default value until all statuses are set. Applies the specific Pact Status to the weapon in the specified position.

***Example Usage:***
-   `CL_ApplyStatusBulk({'CL_CHILLED', 'CL_STATUS_ALTERWEAPON_ENFLAME'}, {context.Target, GetActiveWeapon(context.Source)}, {75, 95}, {5, 3})`
Applies CL_CHILLED to the Target of the spell, 75% chance for 5 rounds. Applies CL_STATUS_ALTERWEAPON_ENFLAME to the Caster's Weapon for 3 turns, 95% to succeed.
-   `CL_ApplyStatusBulk({'CL_STATUS_BRAVERY', 'CL_STATUS_LESSER_WARD'}, {context.Target}, {100, 55}, {2})`
Applies CL_STATUS_BRAVERY(100% chance) and CL_STATUS_LESSER_WARD(55% chance) to the Target for two turns.

---


## Conditionals

`CL_ActiveWeaponHasStatus` - _Params_: `statusName`: String representation of Status Name

***Introduced:*** _2.0.4.2_

Returns True if Active Weapon has Status

---

`CL_AttackIsSpell` - _Params_: `context`: Context

***Introduced:*** _2.0.4.2_

Returns True if Attack Type is either a Melee Spell Attack or a Ranged Spell Attack.

---

`CL_HasPactWeapon` - _Params_: `entity`: Entity, mainHand

***Introduced:*** _2.0.4.2_

Same as vanilla `HasPactWeapon()` function, only it uses `CL_HasStatusFromArray` by passing in an array of all PACT_BLADE statuses included in the library in addition to the vanilla version. 

---