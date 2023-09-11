## Conditionals

These functions return true or false depending on specific situations.

---

### `CL_ActiveWeaponHasStatus`

***Introduced:*** _2.0.4.2_

***Parameters:*** `statusName`: String representation of Status Name

Returns True if Active Weapon has Status

---

### `CL_AttackIsSpell`

***Introduced:*** _2.0.4.2_

***Parameters:*** None

Returns True if Attack Type is either a Melee Spell Attack or a Ranged Spell Attack.

---

### `CL_HasPactWeapon` - _Params_: `entity`: Entity, mainHand

***Introduced:*** _2.0.4.2_

***Parameters:*** 

- `entity` - Target object to check
- `mainHand` - Boolean value for if weapon is in the mainhand or offhand slot.

Same as vanilla `HasPactWeapon()` function, only it uses `CL_HasStatusFromArray` by passing in an array of all PACT_BLADE statuses included in the library in addition to the vanilla version. 

---