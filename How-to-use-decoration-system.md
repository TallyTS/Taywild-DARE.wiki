# Overview
The `Decoration System` allows the player to decorate the tree, as well as remove pickup objects to gain resources used to create new decorations.
Types of interactable objects:
Furniture Object - Objects that the player can create and move.

Style Object - Objects in the world that the player can change visually, but not move or destroy.

Pickup Object - Objects that the player can destroy to gain resources. May regrow overtime.

Pickup Block Object - A pickup object that has a player collider. Once destroyed the collision is disabled.

# Decoration system in editor
## Setting up furniture objects
Furniture objects are created by the player and so decoration objects pre-placed in the world should be kept at a minimum.

New Furniture object prefabs should be created by navigating to `Prefabs > Decoration > Objects > Furniture`. Right Clicking on the Furniture Object prefab, then selecting: `Create > Prefab Varient`

On the new Varient name it: FurnitureObject-`name here`. Such as FurnitureObject-TwigDesk.

`WILL ADD REST ONCE SYSTEM IS DEVELOPED`

## Setting up style objects
`WILL ADD REST ONCE SYSTEM IS DEVELOPED`

## Setting up pickup objects
Pickup objects are part of the enviroment and should be placed in the hierachy within the partition they are located under the Decoration group `NEED TO ADD THIS`

To create a new pickup object navigate to `Prefabs > Decoration > Objects > pickup`. Right click on either PickupObject or PickupBlockObject and select: `Create > Prefab Varient`

On the new Varient name it: PickupObject-`NameHere` or PickupBlockObject-`NameHere`. Such as `PickupObject-TwigBush` or `PickupBlockObject-Bramble`.

Then move the varient into folder that corresponds to it's type.

To change the Hitbox for interacting with Pickup Objects change the Box Collider 2D on the Pickup Object

**Important**: Set health, sprite, and sprite base first then right click on the script in the inspector and select `Set Sprite` then `Setup Damage Arrays`. Select `Set Sprite` whenever Sprite or Sprite Base are changed. Only select `Setup Damage Arrays` when changing health.

### Variables:
**Health Max** - How many pulls until the object breaks. _Use Setup Damage Arrays after changing_

**Sprite** - The sprite to be displayed when at full health. _Use Set Sprite after changing_

**Base Sprite** - (Optional) The sprite base to be displayed at full health. If the object has 1 health then this will stay after the object is broken. _Use Set Sprite after changing_

**Blocking Collider** - (PickupBlockObject only) The collider that blocks player movement. Set it's size by double clicking the prefab and selecting the `Blocking Collision` GameObject. Then edit it's Box Collider 2D.

**Pull break distance** - How far the object must move before taking damage. High values can look weird.

**Drag move speed** - How fast the furniture moves towards the selector. The lower this is the heavier the object looks.

**Vibration Max** - How much the object will vibrate when close to breaking. Should be set low for heavy/resistant objects.

**Vibration Speed** - How fast the object will vibrate. Should be set low for heavy objects.

**Respawn cooldown** - How many minutes until the object respawns. If set to 0 then cannot respawn. Won't respawn if the player or a furniture object is infront of it.

**Respawn block layer mask** - Dont touch this. Lets the pickup know that the player and furniture block it from respawning.

**Damage displayed sprites** - _Use Setup Damage Array if health has changed, should have elements equal to health - 1._ Which sprites will be displayed as the pickup is damaged, only use this for Pickup Objects with more than 1 health. Key - Health at which the sprite will be displayed. 1st Value - Sprite that will move. 2nd Value - Sprite that won't move. If the final 2nd value has a sprite then that will show even when the object is destroyed.

**Pickup  break items** - _Use Setup Damage Array if health has changed, should have elements equal to health._ The items that will be added to the inventory after damaging breaking the pickup. Use the +/- to add or remove items (From elements inside Pickup Break Items). Key - The item type to be added. Value - The number of items to be added, the first number is the minimum and the second is the maximum, if the maximum is 0 the the minimum will just be added.

# Decoration system in game
## Edit mode
While in-game press tab to enter edit mode, while in edit mode a selector follows the mouse.

## Decoration Objects

## Style Objects

## Pickup Objects
Hover over the pickup object with the selector then hold down the left mouse button and drag away from the pickup. Once far enough away for enough time the pickup object will take damage and add its items to the player's inventory. After enough damage the pickup object is disappear until
