# ParamUtils class
 

***

## Constructors
**new**(): *ParamUtils*  
>Locates, initialises the *ParamPatch* address, fills *masterParamTable* and creates a new ParamUtils object.

***

## Properties
Name | Type | Description
---- | ---  | -----------
**masterParamTable** | table | Table of all params names as key and addresses as value.
**patchBackUp**| table | Key is the UUID of the backup, Value is a table of PatchInfo objects.
**patchBackUpOld**| table | Old backup table for compatibility.

***

## Methods
**destroy**()
>Unregister *ParamPatchBase* and *ParamPatch* that were registered in constructor. 

**toHex**(number: *decimal*, length: *decimal*): *string*
>Converts a decimal value to hex string. 

Parameter | Type | Description
--------- | ---  | -----------
**number** | decimal | Number that should be converted.
**length** | decimal | Length that the string must have at the end. It adds 0 of the left side.
*return* | string | Decimal number as Hex string.

Example:  
```lua
print(paramUtils:toHex(10, 4)) -- 000A

print(paramUtils:toHex(10)) -- A
```

WIP