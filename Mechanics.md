# Mechanics  [> Back to Index](https://github.com/halbear/Swashbucklers/wiki)
***
### The swashbucklers mod ID is "hpm" standing for "hals pirate mod", the original name of the mod, any commands that involve the ships will use "hpm" not "swashbucklers" unless referring to the "swashbuckler" ship in the mod
### While being a relatively basic mod, swashbuckler does have a variety of mechanics that might need some documentation, especially with the more server side features being added in the newer updates

# Weapons
***
### `i will update this page with information on the weapons soon but a basic breakdown is`
### hand cannon is a handheld weapon and crafting item, you can fire cannonballs from it, the cannonballs deal explosive damage to terrain and players
### upgraded swashbuckler has a front facing cannon, by default this is fired by pressing 'h'
### the Military Cutter has 3 cannons, front facing, left, right, these are controlled with 'g', 'h', 'j' `In versions prior to 2.6.6, the Military Cutter has 1 front facing cannon`

# Spanner tool
***
<img src="https://github.com/halbear/Swashbucklers/blob/main/SpannerTool.png" alt="Spanner Tool" width="400"/>

### The spanner is a tool in swashbucklers that enables the player to repair and pick up their existing ships, if a ship is in a damaged state the player can repair the ship by left clicking it with the spanner, however this will empty the inventory, if the ship is not damaged but hurt, left clicking with the spanner will heal to full Health rather than needing a healing potion
## Healing
### healing a boat is simple, by left clicking with a spanner it will heal the boat to max health while dealing 1 durability damage to the Spanner Item
## Repairing
### You repair a ship by left clicking, or hitting, the damaged ship while holding a spanner in your primary slot, it will take 2 Durability to repair a broken ship, the spanner has 50 uses
<img src="https://github.com/halbear/Swashbucklers/blob/main/ShipRepair.png" alt="Ship Repair" width="1400"/>

### In the image above the Cutter has been left clicked by the player holding a spanner
## Picking Up a Ship
### You can pick up existing ships if they are fully repaired by shift + left clicking on the ship, it will empty the ships inventory and remove the entity, returning the item to the player
### `In versions before "Swashbucklers! V2.6.6" repairing and picking up any ships will remove any NBT data attached to that ship, such as nametags, potion effects and entity variables`
<img src="https://github.com/halbear/Swashbucklers/blob/main/ShipPickup.png" alt="Ship Pickup" width="1400"/>

### In the image above the Cutter has been SHIFT left clicked(left clicked while crouching) by the player holding a spanner

# GameRules & Commands
***
### The gamerule "/shipspeed" is a serverside gamerule that controls the speed multiplier for the ship speed, by default the value is 100, for 100% throttle, changing the variable will change the max throttle for the entire server, "/shipspeed 60" will make the max speed 60% of the default speed
<img src="https://github.com/halbear/Swashbucklers/blob/main/ShipSpeedGif.gif" alt="ship speed gif" width="800"/>

### ships can be summoned with the vanilla command "/summon" as they are entities, in versions below version 2.7, the only way to obtain the steamship is to do "/summon hpm:corvette_steamship" for example
