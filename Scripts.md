AdventureEngine has a custom language called **AdventureScript** that can be used to implement custom functionality, such as custom actions and complex conditions.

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

# Stat Holder References
Almost all elements of a game can be referenced as "stat holders". AdventureScript makes it very easy to get and set values from these stat holders. There are two ways to access stat holders:

1. **From context:** The script execution context often provides relevant stat holders. For example, a script executed by a custom action on a world object would be able to reference that object instance by using `parentObject`.
2. **From reference ID:** Using a reference ID, you can access any instance of a specific type of game data (i.e., actors, items, objects, etc.). For example, an actor with the reference ID "factory_guard_1" could be referenced using `actor("factory_guard_1")`.

## Stat Holders from Context
| Stat Holder Type | Description                               |
| ---------------- | ----------------------------------------- |
| subject          | Subject actor from context                |
| target           | Target actor from context                 |
| player           | Player actor                              |
| parentObject     | Parent object from context                |
| parentItem       | Parent item instance from context         |
| parentArea       | Parent area from context                  |

## Stat Holders from Reference ID
| Stat Holder Type | Description                               |
| ---------------- | ----------------------------------------- |
| actor(id)        | Any actor instance referenced by ID       |
| object(id)       | Any object instance referenced by ID      |
| item(id)         | Any item instance referenced by ID        |
| itemTemplate(id) | Any item template referenced by ID        |
| area(id)         | Any area referenced by ID                 |
| room(id)         | Any room referenced by ID                 |
| scene(id)        | Any scene referenced by ID                |

