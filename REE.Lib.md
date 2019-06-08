# REE.Lib

A series of exported functions that provide common useful functionality (especially in relation to extending REE).

## REE.Lib.Coords

#### GetDistanceBetweenPedAndBlip(ped, blip, calc_z)

**Parameters:**
* **ped** (`float`) - The player ped used to calculate the distance
* **blip** (`table{1,2,3}`) - The blip data used to calculate the distance
* **calc_z** (`nil`, `boolean`) - Whether the z distance should be included in the calculation

Given a ped and a blip table, will determine the distance between the two object. `calc_z` can be provided, and if true, will include the z-distance in the calculation.

## REE.Lib.Render

#### **RenderMapBlip**(blip, icon, color, text)

**Parameters:**
* **blip** (`table{1,2,3}`) - The blip data to render
* **icon** (`float`) - The blip icon to display
* **color** (`float`) - The color to display the blip as
* **text** (`string`) - The text to display for the blip

#### **RenderMapBlipInRange**(ped, blip, range, icon, color, text)

**Parameters:**
* **ped** (`float`) - The player ped to render the blip for
* **blip** (`table{1,2,3}`) - The blip data to render
* **range** (`float`) - The range in which it is visible
* **icon** (`float`) - The blip icon to display
* **color** (`float`) - The color to display the blip as
* **text** (`string`) - The text to display for the blip