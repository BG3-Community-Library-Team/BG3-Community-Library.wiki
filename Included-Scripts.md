# Included Scripts

## Helpers

`CL_ActiveWeaponHasStatus` - _Params_: `statusName`: String representation of Status Name

***Introduced:*** _2.0.4.2_

Returns True if Active Weapon has Status

`CL_AttackIsSpell` - _Params_: `context`: Context

***Introduced:*** _2.0.4.2_

Returns True if Attack Type is either a Melee Spell Attack or a Ranged Spell Attack.

## Conditionals
`CL_HasPactWeapon` - _Params_: `entity`: Entity, mainHand

***Introduced:*** _2.0.4.2_

Same as vanilla `HasPactWeapon()` function, only it uses `CL_HasStatusFromArray` by passing in an array of all PACT_BLADE statuses included in the library in addition to the vanilla version. 