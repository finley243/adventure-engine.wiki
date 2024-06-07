AdventureEngine has a custom language called **AdventureScript** that can be used to implement new functionality, such as custom actions and complex conditions.

# Code Example
```
// Single line comment

/* Multi-line
   comment */

// Function with no return value and no parameters
func math_examples() {
	// Defining variables
	// Integer
	var x = 15;
	// Float
	var y = 3.14f;
	// Boolean
	var is_enabled = true;
	// Strings
	var test_string = "A valid string literal";
	var other_string = 'Also a valid string literal';
	
	// Setting a variable that is already defined in the scope
	x = 10;

	// Modifying a variable
	x += 2;

	// If-else statements
	if (x > 10) {
		// Log a string message to the debug log
		log("Variable x is greater than 10!");
	} else if (x == 10) {
		log("Variable x is equal to 10!");
	} else {
		log("Variable x is less than 10!");
	}

	// Defining sets
	var primes = set(2, 3, 5, 7, 11);

	// Defining lists
	var fruits_ordered = list("apple", "banana", "cherry");

	// Set/list functions
	add(primes, 13);
	remove(fruits_ordered, "banana");
	var fruits_has_cherry = contains(fruits_ordered, "cherry");
	var primes_size = size(primes);
	clear(fruits_ordered);

	// List index accessors
	var names = list("bob", "george", "fred", "charles");
	var name_first = names[0];
	names[2] = "andrew";

	// Lists/sets can contain multiple data types
	var random_set = set(3, "blue", 6.2f, list("orange", 87));

	// For loops (iterate over elements in a set or list)
	for (name_current : names) {
		if (name_current == "bob") {
			// Skip to the next iteration of the loop
			continue;
		}
		log(name_current);
		if (name_current == "george") {
			// Stop iterating
			break;
		}
	}

	// Throw an error with the given message string, which will abort the script and log a stack trace to the debug log
	error("Example function error");
}

// Function with integer return value and one parameter "x"
func int numeric_value(x) {
	// Code here ...
	return 10;
}

// Function that can return any type of value, with one required parameter "message" and one optional parameter "is_modified" (with default value "false")
func any some_value(message, is_modified = false) {
	// Code here ...
	return "example string";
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