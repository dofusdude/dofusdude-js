# dofusdude.Weapon

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ankamaId** | **Number** |  | [optional] 
**name** | **String** |  | [optional] 
**description** | **String** |  | [optional] 
**type** | [**TranslatedId**](TranslatedId.md) |  | [optional] 
**isWeapon** | **Boolean** | always true when the item is a weapon. Many fields are now available. Always check for this flag first when getting single equipment items. | [optional] 
**enhanceable** | **Boolean** | Whether smithmagic can modify the item, from the game&#39;s own item flag (ItemFlags.Enhanceable). | [optional] 
**level** | **Number** |  | [optional] 
**pods** | **Number** |  | [optional] 
**imageUrls** | [**Images**](Images.md) |  | [optional] 
**effects** | [**[Effect]**](Effect.md) |  | [optional] 
**conditions** | [**ConditionNode**](ConditionNode.md) |  | [optional] 
**criticalHitProbability** | **Number** |  | [optional] 
**criticalHitBonus** | **Number** |  | [optional] 
**maxCastPerTurn** | **Number** |  | [optional] 
**apCost** | **Number** |  | [optional] 
**range** | [**Range**](Range.md) |  | [optional] 
**recipe** | [**[Recipe]**](Recipe.md) |  | [optional] 
**parentSet** | [**TranslatedId**](TranslatedId.md) |  | [optional] 
**combat** | [**WeaponCombat**](WeaponCombat.md) |  | [optional] 


