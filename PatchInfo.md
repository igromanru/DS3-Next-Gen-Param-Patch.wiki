## PatchInfo class
PatchInfo is an [entity](https://en.wikipedia.org/wiki/Entity) class for holding informations like address, value, valueType and binaryOffset.  
[[ParamUtils|ParamUtils]] uses the PatchInfo class to decide how to read and write values from an address.


### Properties
Name | Description
---- | -----------
**address** | Target address.
**value** | Value that should be written to the address.
**valueType** | Type of the value.
**binaryOffset** | If the value type is BINARY, this offsets decides which bit should be written.

### Enums
#### BINARYOFFSET
Property | Value
-------- | -------
ONE | 1  
TWO | 2
THREE | 4
FOUR | 8
FIVE | 16
SIX | 32
SEVEN | 64
EIGHT | 128

#### TYPE
Property | Value
-------- | -------
BINARY | 0 
BYTE | 1
TWO_BYTE | 2
FOUR_BYTE | 3
EIGHT_BYTE | 4
FLOAT | 5