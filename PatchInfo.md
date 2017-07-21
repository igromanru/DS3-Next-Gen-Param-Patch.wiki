# PatchInfo class
PatchInfo is an [entity](https://en.wikipedia.org/wiki/Entity) class for holding informations like address, value, valueType and binaryOffset.  
[[ParamUtils|ParamUtils]] uses the PatchInfo class to decide how to read and write values from an address.

***

## Constructors
**new**(address: *deciaml*, value: *deciaml*, valueType: *deciaml*, binaryOffset: *deciaml*): *PatchInfo*

Parameter | Type | Description
--------- | ---  | -----------
**address** | decimal | Assigns address property.
**value**| decimal | Assigns value property.
**valueType**| decimal | Assigns valueType property.
**binaryOffset**| decimal | Assigns binaryOffset property.
*return* | PatchInfo | returns new PatchInfo object

***

## Properties
Name | Type | Description
---- | ---  | -----------
**address** | decimal | Target address.
**value**| decimal | Value that should be written to the address.
**valueType**| decimal | Type of the value.
**binaryOffset**| decimal | If the value type is BINARY, this offsets decides which bit should be written.

***

## Enums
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

***

## Methods
**getBinaryOffset**(value: *decimal*): *BINARYOFFSET*
>Converts binary offset into the proper value from BINARYOFFSET enum.

Parameter | Type | Description
--------- | ---  | -----------
**value** | decimal | Value between 0 and 7 that represents a binary offset.
*return* | BINARYOFFSET | returns value from BINARYOFFSET num.