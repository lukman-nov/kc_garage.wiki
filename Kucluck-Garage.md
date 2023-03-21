# <div align="center"> **Welcome to the Kucluck Garage wiki!** </div>

<div align="center">
<img src="https://media.discordapp.net/attachments/901446802711142460/1060136243377229874/KC.png" width="30%">
<h1><b>KUCLUCK GARAGE</b></h1>
</div>

Kucluck Garages, this is a garage script that has many functions. Starting from the garage of cars, planes or helicopters, and boats, it can also be used to seize vehicles manually or automatically using a predetermined time, and there is also a vehicle lock system. This garage can also be made into private garages, jobs or groups of garages or public garages.

This script is only useful in the ESX Legacy framework, because when I made this script I used the <b>ESX Legacy 1.9.3</b> framework and <b>Game build 2802</b>.

Sorry if this script looks bad :D
Hopefully this script is useful for those of you who download it.

I share this script with you for free.

## Main Features

- Low Resmon (_if you use ox_target_).
- Save Engine Level, Body Level, Fuel Level, Visual Dirt Body and etc.
- Include database, and NPC.
- Include vehicles key System.
- Include Impound and Jobs Impounded.
- Include Private Garage and Jobs Garage.
- Incluce cars, planes or helicopters, and boats Garage & Impound,
- Custom Fee Impound & Fee Garages from vehicle type.
- Include Auto and Manualy Delete Vehicles in Words.
- And more 😄

## Installation

- Download and install all requirements
  - <a href="https://github.com/esx-framework/esx_core">ESX Legacy</a>
  - <a href="https://github.com/overextended/ox_lib">ox_lib</a>
- Download or Clone kc_garage version <a href="https://github.com/lukman-nov/kc_garage">here</a>
- Configure according to your server needs di `config.lua`
- Add `start kc_garage` to your `server.cfg`
- Download optional needs if you want to use
  - <a href='https://github.com/JayMontana36/mythic_notify'>mythic_notify</a>
  - <a href='https://github.com/overextended/ox_target'>ox_target</a>

## Configure

To configure kc_garage, you can see in config.lua, I have written each function.

## How To Fix

### Vehicle Label `NULL`

<div align="center"><img src="https://media.discordapp.net/attachments/1060165701136044052/1087603093962772541/image.png"/></div>

To fix NULL vehicle names when selecting a vehicle you need to add code in vehicle_names.lua for ex: `AddTextEntry('23rs7', 'AUDI RS7 2023')` the first is `<gameName>` and the second is the vehicle's custom Label. to get `<gameName>` you need to look at the vehicle data in `vehicles.meta`.

<div align="center"><img src="https://media.discordapp.net/attachments/1060165701136044052/1087603452181487716/image.png"/></div>

```lua
CreateThread(function()
  AddTextEntry('23rs7', "AUDI RS7 2023") -- (<gameName>, Vehicle Label)
end)
```

## Use Impound For Job

```lua
exports['kc_garage']:JobsImpound('ImpoundName', VehiclePlate, VehiclePropertis, ESX.PlayerData.identifier)
```

`ImpoundName` must be the same as the one in `Config.Impound[ImpoundName]`
