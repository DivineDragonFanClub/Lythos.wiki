(N.B. This page is a work in progress.)


Staves (singular: Staff) are one of the defined weapon types in Fire Emblem Engage. Unlike other weapon types, Staves are subject to additional conditions that affects how skills impacting their effects are designed.


Staves are referenced in many XML files as 'Rod', while the kanji associated with the weapon type is '杖'.

In Item.xml, staves have the following properties:
* they have a 'Kind' value of 7.
* they have a 'RodType' value of either 2 (for healing staves), 3 (for offensive staves), or 0 (for miscellaneous non offensive staves such as Warp). While a value of 1 exists, it is not used in the XML.
* they have a 'UseType' value that is dependent on their primary effect; Araragi's page on Engage Enums collates these nicely, though a table will be added to this page in the future.
* they have a 'RodExp' value defined for the experience given to a user of the staff.
* they have a non-zero 'Endurance' (ie durability) value that does not equal 255 (used for unbreakable items).

In the 相性 (weapon triangle interactions) section of Item.xml and the 'WeaponProhibit' field of Skill.xml, Staves have a weapon flag of 128.

Also in Skill.xml, the following Flag values relate to Staves:
* EnableRod (2048) - a flag that must be enabled to allow the skill in question to activate when a Staff is used.
* SelfHealRod (549755813888) - a flag used in the 自己回復 (Self-Healing) skill learned by High Priests, that allows self targeting with healing Staves.
* OnlyRecvoerRod (1099511627776) - a flag used in Hortensia's 煌めく理力 (Big Personality) personal skill, that selectively affects certain Staves (but not exclusive to only RodType=2; documentation to follow, but certain non-healing Staves are affected, and some ranged healing Staves are not).