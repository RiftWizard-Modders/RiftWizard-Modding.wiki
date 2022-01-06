The 'asset' variable can be used to assign an image to some types of content.  
'asset' must be assigned a list of strings that hold a relative path to the image, minus the extension.  
The path can be either relative to `RiftWizard/rl_data/` or relative to `RiftWizard/mods/`  
**Example:**  
To access image.png in `RiftWizard/mods/ExampleMod/`:
```
self.asset = ['ExampleMod', 'image']
```
To access goblin.png in `RiftWizard/rl_data/char/`:
```
self.asset = ['char', 'goblin']
```

The following types of content support the 'asset' variable:
* Spell - The spell icon
* Item - The item sprite and icon
* Unit - The sprite of the unit
* Tag - Tags can be used as visual effect, in which case Tag.asset determines the sprite of the visual effect
* Buff - The buff's icon that is drawn over units
* Prop - The sprite of the prop

## Spell

[[/assets/asset_spell.png|Spell Asset Example]]  

Spell Icon spritesheets can have any arbitrary number of frames but all the base game spells typically use 8 frames.  
Note that the spell icon is only drawn animated in the right-most panel when examining the spell. In all other instances it draws only the 5th frame (the frame with index 4).

## Item

[[/assets/asset_item.png|Item Asset Example]]  

Item Icon spritesheets are typicially 32x16px .png images.  
Like spell icons, item icons are only animated on tiles and in the right-most panel. In all other instances it draws only the 2nd frame (the frame with index 1).

## Unit

[[/assets/asset_unit.png|Unit Asset Example]]  

Unit spritesheets are typicially 32x48px .png images, but some units (like orbs) use 64x48px images.  
Each frame is a 16x16px sprite on the sheet. The top-most row is completely unused by the game.  
The second row is used for attack animations. Attack animations can have any arbitrary number of frames, but all base game sprites only have 1 attack frame.  
The third and final row is used for idle animations. Idle animations can only have 2 frames that are alternated ingame. The idle animation pauses when the unit is affected by any kind of stun buff. Additionally, the spritesheet should face to the right, as the sprites are drawn horizontally mirrored when the unit turns left.

## Tag

[[/assets/asset_tag.png|Effect Asset Example]]  

Tags not only serve as creature types and spell/skill categories, but are also used to draw effects to the screen.  
Effect spritesheets can have any arbitrary number of frames. Each frame must be a 16x16 sprite.

[[/assets/asset_tag_0.png|Lesser Effect Asset Example]]  

You can additionally supply a spritesheet with _0 appended to create a lesser effect which can be drawn at will.  
This is typically used for missile and beam effects that do not damage the tiles they are drawn on.  
All the base game elements additionally use this lesser effect when 0 damage of that element would be dealt to a unit.

## Prop

[[/assets/asset_prop.png|Prop Asset Example]]  

Prop spritesheets can have any arbitrary number of frames, with each frame being 16x16.

## Buff

[[/assets/asset_buff.png|Buff Asset Example]]  

Buff spritesheets are used for the small animated icon that is drawn over characters when they are affected by certain Buffs.  
The spritesheet must be 4 frames long, with each frame only being 3x3px large.