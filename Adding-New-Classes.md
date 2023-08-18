Note: When adding new races check for class requirements

* First add the new Class name to the `ClassNames` enum in `components/definitions.ts: ClassNames`
* If a magic-using Class, add to `SpellLevels` interface in `components/definitions.ts: SpellLevels, SpellType`
* Add the new Class's Saving Throws data to `data/savingThrows.ts`
* Add the new Class's Ability and Race restrictions to `components/CreateCharacter/CharacterClass/CharacterClass.tsx`
* Add the new Class's Hit Dice to `components/CreateCharacter/CharacterHitPoints/CharacterHitPoints.tsx`
* Add the new Class's Equipment Restrictions to `components/EquipmentStore/EquipmentAccordion/EquipmentAccordion.tsx : availableEquipmentCategories, itemIsDisabled`
* Add the new Class's Attack Bonuses to `data/attackBonusTable.ts`
* Add the new Class's specials and restrictions to `data/classDetails.ts`
* Add the new Class's experience point threshholds to `data/experience-points.js`
* If the new Class uses magic, add its requirements to `modals/LevelUpModal.tsx: SpellSelector`
* If the new Class uses magic, add its spell budgets to `data/spellBudgets.js`
* If the new Class uses magic, add its spells to `data/spells.json`
* Sanity check your localhost `CharacterSheet.tsx` by creating a character of said Class.