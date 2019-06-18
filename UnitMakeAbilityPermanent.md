`native UnitMakeAbilityPermanent takes unit whichUnit, boolean permanent, integer abilityId returns boolean`

设置技能永久性：
- 使用触发器添加给单位的技能是非永久性的。
- 非永久性的技能会在“变身”并恢复后丢失。
- 如果想要在单位“变身”并恢复后仍然保留使用触发器添加的技能，就需要设置其永久性。