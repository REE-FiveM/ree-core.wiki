# REE.Lib
A series of exported functions that provide common useful functionality (especially in relation to extending REE).

## REE.Lib.Anim
These functions are helper functions for interacting with player animations and emotes.

> ### Example: Playing an Emote
> For this example, we're going to register a client command that plays the smoking emote when called. 
> We're going to assume that you already have the `REE` instance. This script will make the player
> take out a cigarette, play the animation for around 30 seconds, and then drop it.
>
> **example/client.lua**
> ```lua
> RegisterCommand("smoke", function()
>   Citizen.CreateThread(function()
>     local ped = GetPlayerPed(-1)
>     REE.Lib.Anim.PedPlayEmote(ped, "SMOKE")
>     Citizen.Wait(30 * 1000) -- wait 30s and then stop smoking
>     REE.Lib.Anim.PedStopEmote(ped)
>   end)
> end)
> ```

### PedPlayEmote(ped, emoteName, immediately)
This will start an emote task on the player, but it will also automatically handle removing their weapon (but not losing it). You can provide an additional `immediately` parameter, to cancel the current animation (will stop mid-frame, and drop any props).

> **Parameters:**
> * **ped** (`float`) - The player ped to play the emote on
> * **emoteName** (`string`) - The name of the emote (from [the REE.Data.Emotes constants](REE.Data.Emotes))
> * **immediately** (`nil`, `boolean`) - Play the emote immediately or queue like normal

### PedStopEmote(ped, immediately)
This will stop any playing emote task. If `immediately` is provided, it will stop immediately. (This also helps with getting out of some bugged scripts).

> **Parameters:**
> * **ped** (`float`) - The player ped to stop the emote on
> * **immediately** (`nil`, `boolean`) - If true, stop the current emote immediately


## REE.Lib.Coords
### GetDistanceBetweenPedAndBlip(ped, blip, calc_z)
Given a ped and a blip table, will determine the distance between the two object. `calc_z` can be provided, and if true, will include the z-distance in the calculation.

> **Parameters:**
> * **ped** (`float`) - The player ped used to calculate the distance
> * **blip** (`table{1,2,3}`) - The blip data used to calculate the distance
> * **calc_z** (`nil`, `boolean`) - Whether the z distance should be included in the calculation

### GetCompassDirectionForEntity(entity)
Returns the human readable compass direction for a given entity.

> **Parameters:**
> * **entity** (`float`) - Any entity that has a heading

## REE.Lib.Entity
### PedRemoveHeldWeapon(ped)
This will switch the ped's currently equipped weapon to their hand (removing any weapon they're holding).

> **Parameters:**
> * **ped** (`float`) - The player ped to remove the weapon from

### PedSpawnInVehicle(ped, model, x, y, z)
This will spawn a vehicle, making sure that it's available on the network for other players. The `x`, `y`, and `z` parameters are all optional, and if omitted will default to the player position.

> **Parameters:**
> * **ped** (`float`) - The ped that the vehicle will be spawned for
> * **model** (`string`) - The model name of the vehicle to spawn
> * **x** (`nil`, `float`) - The x coordinate to spawn the vehicle at
> * **y** (`nil`, `float`) - The y coordinate to spawn the vehicle at
> * **z** (`nil`, `float`) - The z coordinate to spawn the vehicle at

## REE.Lib.Format
### FormatNumbersWithCommas(amount)
This will format a number with commas (American style). Example: `10000 -> 10,000`

> **Parameters:**
> * **amount** (`number`) - The amount to format

## REE.Lib.Native
### DeleteVehicle(veh_entity)
This will delete a vehicle entity using a GTA native.

> **Parameters:**
> * **veh_entity** (`float`) - The vehicle entity to remove

### PromptUserTextInput()
This will display a native GTA prompt asking the user to provide a text input. The input will be returned as a `string`.

> **Returns:** `string`

### GetEntityPositionStreetNames(entity)
This will return either none, one, or two street names. This will directly return the "nice" street names for you.

> **Parameters:**
> * **entity** (`float`) - The entity whose coordinates we will use

> **Returns:**
> `table{ A = nil|string, B = nil|string }`

## REE.Lib.Render

### **RenderMapBlip**(blip, icon, color, text)

> **Parameters:**
> * **blip** (`table{1,2,3}`) - The blip data to render
> * **icon** (`float`) - The blip icon to display
> * **color** (`float`) - The color to display the blip as
> * **text** (`string`) - The text to display for the blip

### RenderMapBlipList(list, icon, color, text)

> **Parameters:**
> * **list** (`table`) - The table of blips that will be rendered
> * **icon** (`float`) - The icon to use for all blips
> * **color** (`float`) - The icon color to use
> * **text** (`string`) - The blip name

### RenderMapBlipInRange(ped, blip, range, icon, color, text)

> **Parameters:**
> * **ped** (`float`) - The player ped to render the blip for
> * **blip** (`table{1,2,3}`) - The blip data to render
> * **range** (`float`) - The range in which it is visible
> * **icon** (`float`) - The blip icon to display
> * **color** (`float`) - The color to display the blip as
> * **text** (`string`) - The text to display for the blip

### RenderMapBlipListInRange(ped, list, range, icon, color, text)
> **Parameters:**
> * **ped** (`float`) - The player ped that will see the blips
> * **list** (`table`) - The list of blips to render nearby
> * **range** (`float`) - The range in which to display them on the map
> * **icon** (`float`) - The icon to display them with
> * **color** (`float`) - The color the icons will be
> * **text** (`string`) - The text to display for the blip