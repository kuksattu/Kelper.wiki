> TLDR;  
> The interactable entity plays a custom animation when the player presses the interact button near it.  
> The entity also causes the player to play a custom animation.  
> All sprites are handled through Sprites.xml

ℹ️ Be sure to look at the example map provided with the mod.

# Settings

![image](https://github.com/kuksattu/Kelper/assets/111910177/5e116d16-ba70-4aee-be21-dd54006c48ac)

### Editor Sprite
- The image defined in this path is shown in the Loenn editor.  
- It's relative to `Atlases/Gameplay/` and does not contain the file extension.

### Player Offset
- Determines the position the player walks to before playing the animation.
- Set to 999 to disable player walking and turning.

### Interaction Radius
- Determines how far the player is able to interact with the entity.

### Flip Entity X
- Flips the entity. Is also visible in Loenn when you save changes.

### Flip Player X
- By default the player faces the center of the entity. Enabling this will make the player face away from the entity.

### Indicator
- Whether to show the speech bubble or not.

### Flag
- Sets a flag when the interact animation starts.

### One Use
- Makes the entity interactable once per a playthrough of the map.
- If the entity is loaded again after interacting with it, it will try to play an animation ID `finished` if it finds one.

***

### Entity Sprite ID
- This is the sprite ID of the entity in Sprites.xml. In this example it is `interactable_sunny_cat`
- Note that you can use the Sprite ID's path to use any image from any mod.
![image](https://github.com/kuksattu/Kelper/assets/111910177/4d7ac968-5996-4233-bbce-95ad6abbcde4)
- `idle` animation is played automatically when the entity loads in.
- `interact` animation is played when the player interacts with the entity.
- `finished` animation is played when an entity that has been marked `One Use` is loaded again after interacting with it. If not present, `idle` is used.
> ℹ️ Imagine turning on a TV. `Idle` is the TV turned off, `interact` is the screen flashing on and displaying the logo and `finished` is the TV playing a broadcast.  
> Note that you can change the `goto` statement to the `finished` animation.

***

### Player Animation ID
- This is the animation ID that should be played from the Sprite ID `kelper_playerAnimations`
- ⚠️ `kelper_pet` is a special animation ID that **does not** appear in the Sprites.xml. It plays the HonlyHelper pet animation for backwards compatibility with other mods and skins. It is recommended to use this animation ID for all petting purposes.
- It is recommended to use a unique path for all player animations: `yourNickName_yourModName_yourAnimationName`

![image](https://github.com/kuksattu/Kelper/assets/111910177/063c5e8a-4062-4c4d-ac14-9c2e2cb0a6ed)

#### Playing existing animations
- If the animation ID matches an animation that the player (or skin) already has, it will be played instead.
- For example setting the Player Animation ID to `throw` will play the throw animation from the player or the active skin.
- Leaving the Player Animation ID empty and setting Player Offset to `999` will make the player not react at all.


# Skinmod Support
- You can add the `Player Animation ID` into your skin just like any other animation.
- ℹ️ You can reskin the `kelper_pet` animation ID just like any other animation ID.
![image](https://github.com/kuksattu/Kelper/assets/111910177/42db7b71-76a6-4add-97c9-700dd3fcd116)


# Presets
- Kelper comes with a few existing entities and player animations.
### Entity Sprite IDs
- interactable_sunny_cat
- interactable_sunny_loaf
- interactable_black_cat
- interactable_brown_cat
- interactable_gray_cat
- interactable_orange_cat
- interactable_qtpi_cali (requires qt.pi's Cat Pack)
- interactable_qtpi_pumpkin (requires qt.pi's Cat Pack)
- interactable_kelper_coin
- interactable_kelper_pico8

### Player Animation IDs
- kelper_pet
- kelper_reachDown
- kelper_reachUp
- kelper_touch

