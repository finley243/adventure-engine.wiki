AdventureEngine has a custom language called **AdventureScript** that can be used to implement new functionality, such as custom actions and complex conditions.

# Code Samples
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
Almost all elements of a game can be referenced as "stat holders". AdventureScript makes it very easy to get and set values from these stat holders. There are three types of stat holder references:

1. **From context:** The script execution context often provides relevant stat holders. For example, a script executed by a custom action on a world object would be able to reference that object instance by using `parentObject`.
2. **From reference ID:** Using a reference ID, you can access any instance of a specific type of game data (i.e., actors, items, objects, etc.). For example, an actor with the reference ID "factory_guard_1" could be referenced using `actor("factory_guard_1")`.
3. **From expression:** If you have an expression (e.g., a variable, a function return, etc.) and its value is a stat holder, you can reference that stat holder directly.

## Holder Types
### From Context
| Stat Holder Type | Description                               |
| ---------------- | ----------------------------------------- |
| subject          | Subject actor from context                |
| target           | Target actor from context                 |
| player           | Player actor                              |
| parentObject     | Parent object from context                |
| parentItem       | Parent item instance from context         |
| parentArea       | Parent area from context                  |

### From Reference ID
| Stat Holder Type | Description                               |
| ---------------- | ----------------------------------------- |
| actor(id)        | Any actor instance referenced by ID       |
| object(id)       | Any object instance referenced by ID      |
| item(id)         | Any item instance referenced by ID        |
| itemTemplate(id) | Any item template referenced by ID        |
| area(id)         | Any area referenced by ID                 |
| room(id)         | Any room referenced by ID                 |
| scene(id)        | Any scene referenced by ID                |

### From Expression
To reference a stat holder from an expression (e.g., a variable referencing a stat holder), enclose the expression in parentheses. For example, if you have a variable `actorRef` referencing an actor, you can get the actor's HP like this:

`stat.(actorRef).hp`

## Usage
Stat holder references of any type are used in essentially the same ways. They can be used to retrieve a value from the stat holder, set a value on the stat holder, or retrieve a stat holder expression.

### Getting Stat Values
Stat values can be retrieved using the following format:

`stat.holderType.statName`

This can be used as an expression anywhere in a script. For example, a variable storing the current HP of the player would be declared like this:

`var playerHealth = stat.player.hp;`

### Setting Stat Values
Stat values can be set using the same syntax as assigning a variable, replacing the variable name with a stat reference. For example, setting the current HP of the player to 20 would be done like this:

`stat.player.hp = 20;`

You can also use relative assignments (i.e., `+=`, `-=`, etc.) to modify the values of stats. For example, you could increase the player's HP by 5 like this:

`stat.player.hp += 5;`

### Getting Stat Holder Expressions
Stat holders themselves can be retrieved as expressions. They can then be assigned to variables, passed as function parameters, etc. Stat holder expressions can be retrieved using the following format:

`statHolder.holderType`

For example, a variable storing a reference to the actor with ID "factory_guard_1" would be declared like this:

`var guardActor = statHolder.actor("factory_guard_1");`

To access stats from this stat holder, you can then reference the variable as a stat holder type like this:

`var guardHealth = stat.(guardActor).hp;`

## Sub-holders
Some stat holders have sub-holders, which are essentially references to related stat holders. For example, an actor has a sub-holder called `area` that is a direct reference to the actor's current area.

Any statement in which stat holder references are used allows the use of sub-holders. For example, the following statement would retrieve the value of the `price` stat from the template of an item instance with ID "sword_steel_4":

`stat.item("sword_steel_4").template.price`

Sub-holders can also have a local ID in cases where there is more than one sub-holder of the same type on a given stat holder. For example, accessing the ID of the item that is equipped in the player's "hand_main" equip slot would be done like this:

`stat.player.equipped_item("hand_main").id`

Sub-holder references can be chained together (i.e., accessing a sub-holder of a sub-holder). For example, getting the ID of the _template_ of the item referenced in the above line would be done like this:

`stat.player.equipped_item("hand_main").template.id`