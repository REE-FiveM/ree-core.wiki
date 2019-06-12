# REE.Lib.Native
## DeleteVehicle(veh_entity)
This will delete a vehicle entity using a GTA native.

> **Parameters:**
> * **veh_entity** (`float`) - The vehicle entity to remove

## PromptUserTextInput()
This will display a native GTA prompt asking the user to provide a text input. The input will be returned as a `string`.

> **Returns:** `string`

## GetEntityPositionStreetNames(entity)
This will return either none, one, or two street names. This will directly return the "nice" street names for you.

> **Parameters:**
> * **entity** (`float`) - The entity whose coordinates we will use

> **Returns:**
> `table{ A = nil|string, B = nil|string }`
