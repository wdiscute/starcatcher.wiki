Starcatcher is a fishing mod, adding a new fishing minigame, 90+ fishes, different hooks and bobbers, secrets, trophies and more!

This wiki will try it's best to go through all the systems and provide a more in-depth explaination than the in-game guide which purposely hides some of the system's underlying behaviours.

> [!WARNING] 
> 🛑 Everything in Starcatcher is Data-Driven! If you're Starcatcher as part of a modpack there is a high chance
> some systems, loot, or available fishes have been modified in some way or disabled!


# Getting started

## Starcatcher's Rod
Starcatcher does not modify the vanilla fishing rod behaviour, as such if you wish to interact with the mod you'll first need a Starcatcher's rod!

To craft it you'll need some sticks, a Starcatcher's Twine, and an Iron Hook.

<img width="385" height="193" alt="image" src="https://github.com/user-attachments/assets/10f3394f-78fb-4821-bed7-68a721f5025c" />

<img width="381" height="189" alt="image" src="https://github.com/user-attachments/assets/3bb922e2-6112-45a8-99a7-ad3a5e0369ab" />

<img width="384" height="191" alt="image" src="https://github.com/user-attachments/assets/b38c36b8-84aa-4fc4-82d7-99a0d2779407" />

## Starcatcher's Menu

By crouch + right clicking, you can open the rod's menu where you may add or replace your hook, bobber and baits. Each of these will modify fishing in some way. Check the corresponding section for more information on their effects.

<img width="541" height="510" alt="image" src="https://github.com/user-attachments/assets/f9930ad7-a4b8-4501-bacb-269bfaeb571b" />


# Fishing

## Casting

As with vanilla fishing, right clicking with the rod in your hand will cast your hook.

<img width="854" height="480" alt="image" src="https://github.com/user-attachments/assets/29a98c7f-8ac5-4d14-ba6b-56da8c50d43f" />

Once a fish has bitten, an exclamation mark will show above the hook [likely to be reworked in the furure].

<img width="854" height="480" alt="image" src="https://github.com/user-attachments/assets/b7e34d01-1859-4656-8df5-c24273ec2c93" />

You must then right click with your rod. If you caught a fish, the fishing minigame will start. In the case of secrets, trophies, and trash the minigame will be skipped and you will get the item directly.

## Fishing minigame

### Minigame

During the fishing minigame your objective is to pull the fish out of the water by hitting the green sweet-spots which will boost your fish upwards. Missing a sweet-spot will push your fish down, eventually letting it escape. 

<img width="739" height="572" alt="image" src="https://github.com/user-attachments/assets/e1113b92-f8d2-4d14-9b17-608be2e9df26" />

Completing the minigame awards you with the fish, alongside experience based on the fishe's rarity.

**Common** fishes award **4** experience points.
**Uncommon** fishes award **8** experience points.
**Rare** fishes award **12** experience points.
**Epic** fishes award **20**  experience points.
**Legendary** fishes award **35** experience points.

> [!NOTE] 
> Fish difficulty, including sweet-spot reward, sweet-spots available, penalty, decay rate etc., are all data-driven! 
> Head over to the modpack developer area if you wish to modify these for your modpack.

### Treasure

Every so often you might find a treasure! Treasure only show up when fishing higher difficulty fishes.

<img width="752" height="546" alt="image" src="https://github.com/user-attachments/assets/d3f0c4de-9dbc-4345-be4c-c9107a5ea014" />

To successfully grab the treasure you must hit the red sweet-spots until the bar on the left is completely full, and then finish the fishing minigame.

Treasures will often award you with new hooks and bobbers to use!

# Hooks

### Obtaining hooks

Hooks are mostly obtained through treasures, however some of them might have other requirements or an extra way to get them. Head over to the Secrets area to learn more.

Hooks need to be equipped in your Starcatcher rod's menu to have an effect.

<img width="479" height="183" alt="image" src="https://github.com/user-attachments/assets/d64dea84-cc21-4587-a147-3d963d298625" />

### Iron Hook
This is the hook your rod comes with and provides no special effects.

### Gold Hook
Whilst the Gold Hook is equipped the amount of exp you get will be increased based on the maximum consecutive green sweet-spots hit during the minigame.

The formula is: `base_exp * (consecutive_hits / 3) + 1`

This means that if you hit 8 sweet-spots in a row, miss one, and then hit 3 after, your `consecutive_hits` score will be 8.

### Shiny Hook
Whilst the Shiny Hook is equipped, hitting 3 green sweet-spots in a row will force a treasure to appear!

### Crystal hook

