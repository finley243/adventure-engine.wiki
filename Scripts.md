AdventureEngine has a custom language called **AdventureScript** that can be used to implement custom functionality (such as actions and complex conditions) without needing to modify the engine itself.

The following is an example of a function written in AdventureScript, which takes an equip slot as a parameter and causes the current subject actor (part of the script execution context) to drop any item they have equipped in that slot.

```
func drop_equipped_specified_slot(equippedSlot) {
	if (stat.subject.("has_equipped_" + equippedSlot)) {
		var dropAreaID = stat.subject.area.id;
		var equippedItemID = stat.subject.equipped_item(equippedSlot).id;
		transferItem(transferType = "instance", from = stat.subject.inventory, to = stat.area(dropAreaID).inventory, item = equippedItemID);
		sensoryEvent(phrase = "forceDrop", area = stat.subject.area.id);
	}
}
```