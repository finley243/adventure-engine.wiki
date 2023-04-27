# Data Types
- boolean
- int
- float
- string
- stringSet
- inventory
- noun

All expressions (except constants) require an attribute "dataType" with one of the previous values.

# Expression Types
## constant
A constant/literal value. Data type will be inferred from the provided value.

For boolean, int, float, and string, the value can be specified in a single attribute "value" (i.e., `<expression value="3.5"/>`).

Boolean values can be specified as `"t"`/`"f"` or as `"true"`/`"false"` (ignoring case). Numerical values will be interpreted as floats if they contain a decimal point, and as integers if they do not. Any value that does not fit these conditions will be interpreted as a string.

Strings can additionally be specified as text content between tags (i.e., `<expression>string of words</expression>`). The latter method will always result in a string, even if the value would otherwise be interpreted as a different data type (e.g., `"false"`, `"3"`, `"1.4"`).

For string sets, the values can be specified as child tags as follows:

```
<expression>
    <value>string 1</value>
    <value>string 2</value>
</expression>
```

## stat
A value retrieved from a game object (Actor, WorldObject, Area, Item, etc.).

Takes a StatHolderReference and an attribute "stat" that specifies the name of the stat to retrieve from the selected StatHolder.

## global
A value stored globally by name (global values can be modified by scripts). Includes all data types except inventory and noun.

Takes an attribute "globalID" that specifies the name of the global value to retrieve.

## parameter


## sum


## product


## toString


## randomStringFromSet


## buildStringSet


## size


## round


## conditional
