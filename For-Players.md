Starcatcher is a fishing mod, adding a new fishing minigame, 90+ fishes, different hooks and bobbers, secrets, trophies and more!

This wiki will try it's best to go through all the systems and provide a more in-depth explaination than the in-game guide which purposely hides some of the system's underlying behaviours.

> [!WARNING] 
> 🛑 Everything in Starcatcher is Data-Driven! If you're Starcatcher as part of a modpack there is a high chance
> some systems, loot, or available fishes have been modified in some way or disabled!


# Getting started

## Starcatcher's Guide

Starcatcher features a very dinamic in-game guide, which will display a lot of info related to everything the mod has, and information specific to your player, such as which fishes you've caught, your trophies, secrets found and more!

The guide book can be crafted by combining a book with your Starcatcher's Rod. It will not consume the rod.

<img width="387" height="193" alt="image" src="https://github.com/user-attachments/assets/f23bbc44-f384-459f-a230-ec0ecac82ce4" />

<img width="619" height="387" alt="image" src="https://github.com/user-attachments/assets/32546576-51bd-4d6c-81aa-5bea273e9023" />

This wiki will not cover all the inner works of the guide. Make sure to check it in-game!

<img width="619" height="387" alt="image" src="https://github.com/user-attachments/assets/e8b905d5-779c-4551-941a-9b37569bca07" />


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

Every hook is displayed in the in-game Starcatcher's Guide with a basic description. This wiki purposely provides slightly more information about them than the guide.

## Obtaining hooks

Hooks are mostly obtained through treasures, however some of them might have other requirements or an extra way to get them. Head over to the Secrets area to learn more.

Hooks need to be equipped in your Starcatcher rod's menu to have an effect.

<img width="479" height="183" alt="image" src="https://github.com/user-attachments/assets/d64dea84-cc21-4587-a147-3d963d298625" />

### Iron Hook
This is the hook your rod comes with and provides no special effects.

<img width="705" height="210" alt="image" src="https://github.com/user-attachments/assets/796bf7e0-2d7f-4c2f-a35b-e22a9b9dd53f" />

### Gold Hook
Whilst the Gold Hook is equipped the amount of exp you get will be increased based on the maximum consecutive green sweet-spots hit during the minigame.

The formula is: `base_exp * (consecutive_hits / 3) + 1`

This means that if you hit 8 sweet-spots in a row, miss one, and then hit 3 after, your `consecutive_hits` score will be 8.

<img width="738" height="268" alt="image" src="https://github.com/user-attachments/assets/f0286fbc-13b3-442f-8415-84b13b841007" />

### Shiny Hook
Whilst the Shiny Hook is equipped, hitting 3 green sweet-spots in a row will force a treasure to appear! Simple as that.

<img width="751" height="274" alt="image" src="https://github.com/user-attachments/assets/c02bcff2-ab74-405e-b64a-db1a1b3d9e35" />

### Crystal Hook
The Crystal Hook is (currently) the only way to allow for lava-fishing. Behind the scenes it simply prevents the hook from being killed by lava.

<img width="912" height="250" alt="image" src="https://github.com/user-attachments/assets/fc84327e-7638-4daa-a94b-8d93c2ca705b" />

### Mossy Hook

The Mossy Hook increases the difficulty of fishes, but completing a **Perfect Catch** will award you with a treasure!

Specifically, if the fish is `common`, `uncommon` or `rare` the difficulty will be increased to the following, otherwise it will keep it's original difficulty, and still award the treasure.

<img width="602" height="386" alt="image" src="https://github.com/user-attachments/assets/8e4a7367-17c4-4f7e-910a-4d3e199fd5ea" />

<img width="814" height="273" alt="image" src="https://github.com/user-attachments/assets/4b37e27d-ea31-47c1-befd-174799ed1f41" />

### Split Hook
Whilst equipped, completing a **Perfect Catch** will award you two fishes instead of just one. Specifically, it sets the itemstack count to 2, so an item which can only be single stacked, like an enchanted book, is not affected by this hook.

<img width="815" height="247" alt="image" src="https://github.com/user-attachments/assets/461e27b4-40f2-4d7b-9610-790894a9acf9" />

### Stone Hook
Whilst equiped, hitting a sweet-spot will stop the fish from naturally decaying. Missing a sweet-spot will apply a penalty as usual.

The amount of time the fish is held is based on the rarity, specifically:

40 ticks for common fish (2 seconds)
20 ticks for common fish (1 second)
15 ticks for common fish (0.75 seconds)
10 ticks for common fish (0.5 seconds)
5 ticks for common fish (0.25 seconds)

<img width="842" height="257" alt="image" src="https://github.com/user-attachments/assets/8a24b080-bdc0-4870-92fc-ae2878b71876" />

# Bobbers
Bobbers mostly provide some fun and goofy visual changes. Similar to Hooks, Bobbers are displayed in the in-game Starcatcher's Guide. This wiki purposely provides slightly more information about them than the guide.

The only bobber that affects the minigame is the Steady Bobbers, this is done on purpose to allow for it to pair with Hooks such as the Stone Hook or Crystal Hook to aid players who might struggle with the minigame for harder difficulty fishes.

## Obtaining Bobbers

Bobbers are only obtained through treasures.

<img width="478" height="186" alt="image" src="https://github.com/user-attachments/assets/a0c6e9d3-8225-4aa4-9cb1-f668d8a7c8b9" />

### Creeper Bobber
Whilst equipped, there is a 20% chance fishing will instead reel in a creeper.

<img width="766" height="246" alt="image" src="https://github.com/user-attachments/assets/f7fdf37a-2ec3-4133-ae66-8c1738a9b8e7" />

### Glitter Bobber
Whilst equipped, the particles for hitting sweet-spots will be sparkly and glittery. That's all.

<img width="494" height="216" alt="image" src="https://github.com/user-attachments/assets/eae9c58b-bb70-4fc2-9a7f-a8fef6c963e7" />

### Colorful Bobber
Whilst equipped, the color of the bobber, fishing line, and sweet-spot particles will be be of whatever color the Colorful Bobber is currently holding.

You may change the color being held by right clicking with the bobber in your hand. A message in the action bar will show containing the new color.

<img width="583" height="215" alt="image" src="https://github.com/user-attachments/assets/35c821a1-97bd-4c82-992f-695a03793c06" />

### Frugal Bobber
Whilst equipped, bait will only be consumed 20% of the time.

<img width="857" height="249" alt="image" src="https://github.com/user-attachments/assets/41a5da64-2f69-4d4c-be2b-4e1e46a451e5" />

### Steady Bobber
Whilst equipped, the size of green sweet-spots will be increased, making them easier to hit.

<img width="259" height="351" alt="image" src="https://github.com/user-attachments/assets/aee89afb-d9e8-4fc3-97b6-67b035a0adac" />
<img width="271" height="345" alt="image" src="https://github.com/user-attachments/assets/6fd17dda-703d-46e4-a424-0bc9b816d34f" />

Specifically, thin sweet-spots will increase their hitbox by 4 degrees, and large sweet-spots will increase their hitbox by 10 degrees.

<img width="757" height="249" alt="image" src="https://github.com/user-attachments/assets/da72a41f-d44b-4459-a928-8e9ba8fe0636" />

### Impatient Bobber
Whilst equipped, fish will bite quicker. 
Specifically, from 1/100 every tick (with a min of 100 ticks, and a max of 300 ticks), to 1/20 every tick (with a min of 80 ticks).

<img width="965" height="251" alt="image" src="https://github.com/user-attachments/assets/3cbb64ef-73c1-4b97-b341-303a7a763702" />

### Frog Bobber
It doesn't do anything. For now. 

<img width="727" height="245" alt="image" src="https://github.com/user-attachments/assets/6ea1e147-8ffe-4440-8a37-7b2107cde90e" />

# Baits
You may use baits to help track down specific fish. Bait does not make fish bite faster, it simply makes it more likely for fish attracted to that bait to bite instead of others. 

> [!NOTE] 
> Baits are completely data-driven and as such can be any item and affect any fish the modpack developer desires.
> This wiki only covers the default behaviours.

## Obtaining baits

Baits can be crafted, each with their unique recipe. There is currently no built-in other way of obtaining baits, modpack developrs of course can modify this with a custom recipe or custom loot.

### Cherry Bait
Attracts Blossomfish, Petaldrift Carp, Pink Koi, Morganite, Rose Siamese Fish, and blossom Bass (if the Tide mod is installed).

<img width="659" height="217" alt="image" src="https://github.com/user-attachments/assets/acdca3fd-a0fb-4227-9b5a-47382fd2bf10" />
<img width="389" height="194" alt="image" src="https://github.com/user-attachments/assets/26e9b681-1f20-4202-8b97-70cbffb4d573" />

### Lush bait 
Attracts Vivid Moss, Fluttergill (if Tide is installed) and Wildsplash (if Fish of Thieves is installed).

<img width="780" height="214" alt="image" src="https://github.com/user-attachments/assets/94da998c-ba5f-4be8-ac41-00f972986e33" />
<img width="388" height="579" alt="image" src="https://github.com/user-attachments/assets/7ce5ee1d-c735-465d-86dd-aaf3f92c1634" />

### Dripstone Bait
Attracts Fossilized Angelfish, Dripfin, Yellowstone Fish and Dripstone Darter (if Tide is installed).

<img width="771" height="213" alt="image" src="https://github.com/user-attachments/assets/20447562-b260-4324-bc52-fc769e778f47" />
<img width="388" height="385" alt="image" src="https://github.com/user-attachments/assets/084ee63d-6622-4eae-aeac-dc3b64b3e265" />

### Murkwater Bait
Attracts Sludge Catfish, Lily Snapper, Sage Catfish, Mossy Boot (trash), Slimefin Snapper (if Tide is installed), Leech (if Aquaculture is installed) and Box Turtle (if Aquaculture is installed).

<img width="679" height="177" alt="image" src="https://github.com/user-attachments/assets/3ddc8bfe-b2ec-4357-813f-4975a350ca44" />
<img width="386" height="384" alt="image" src="https://github.com/user-attachments/assets/c5b506b2-663a-48f8-9a91-46fc45015db9" />


### Sculk Bait
Attracts Sculkfish, Glowing Dark and Echofun Snapper (if Tide is installed).

<img width="693" height="240" alt="image" src="https://github.com/user-attachments/assets/3e63195d-f739-4954-99ae-bd2d117607f6" />
<img width="386" height="194" alt="image" src="https://github.com/user-attachments/assets/bfba2382-12fa-4164-b081-0251f90b4300" />

### Legendary Bait
Attracts Aurora, Boreal, Azure Crystalback Minnow, Joel, Shroomfish, Lush Pike, Ward, Obsidian Eel, Midas Fish (if Tide is installed), Voidseeker (if Tide is installed), Shooting Starfish (if Tide is installed) and Piranha (if Aquaculture is installed).

<img width="655" height="221" alt="image" src="https://github.com/user-attachments/assets/64e34a10-0262-44c5-9e01-4005a1080441" />
<img width="384" height="382" alt="image" src="https://github.com/user-attachments/assets/f2a6e5ca-029a-401c-8c91-aab4e8231a34" />

### Meteorological Bait
Whilst using this bait, fish ignore their weather conditions, allowing them to be fished in any weather conditions.

<img width="711" height="243" alt="image" src="https://github.com/user-attachments/assets/976aa3d8-47ca-46ab-9272-1730e14486b1" />
<img width="384" height="192" alt="image" src="https://github.com/user-attachments/assets/7661d13e-19a8-48ea-bcfe-33b3a347bdd9" />

# Gadgets

Gadgets are still a WIP feature and are likely to change in the upcoming versions.

Gadgets are obtained through treasures much like Hooks and Bobbers.

Some Gadgets may also be crafted.

### Fish Spotter
This gadget will show you a quick preview of the fishes available around you while it's being held.

<img width="389" height="197" alt="image" src="https://github.com/user-attachments/assets/d7124a29-5c4c-4d6d-a6b1-99a11d4d0d33" />
<img width="854" height="480" alt="image" src="https://github.com/user-attachments/assets/6e95565a-55cc-4582-9ef4-4b6b8bba66a5" />

# Trophies (One-time catches)

## Trophies

> [!NOTE] 
> Trophies are completely data-driven and as such can be any item and have any restriction the modpack developer desires.
> This wiki only covers the default trophies.

Trophies are items that are awarded when fishing and a certain number of restrictions have been met. They server no purpose other than to flex on your friends.

Every trophy you collect will be saved on your Starcatcher's Guide, as proof you've caught it! Trophies can only be caught once.

<img width="325" height="390" alt="image" src="https://github.com/user-attachments/assets/a5381429-d951-4301-99fc-93db72671aa8" />

You may hover the trophy to see it's requirements.

<img width="596" height="385" alt="image" src="https://github.com/user-attachments/assets/8e58aacc-c098-4184-8b8f-09f601266e5d" />

[All Trophies can be found here!](https://github.com/wdiscute/starcatcher/tree/main/src/generated/resources/data/starcatcher/starcatcher/trophy)

## Secrets

> [!NOTE] 
> Secrets are completely data-driven and as such can be any item and have any restriction the modpack developer desires.
> This wiki only covers the default behaviours.

Much like Trophies, Secrets are awarded when fishing and the requirements have been met. Unlike Trophies, Secrets are not shown until caught. As such the requirements are also not shown.

> [!WARNING] 
> THIS NEXT SECTION IS SPOILERS!! It is recommended you play the mod without knowing about how to get each Secret!

[All Secrets can be found here!](https://github.com/wdiscute/starcatcher/tree/main/src/generated/resources/data/starcatcher/starcatcher/trophy)


## Extras

> [!NOTE] 
> Extras are completely data-driven and as such can be any item and have any restriction the modpack developer desires.
> This wiki only covers the default behaviours.

Much like Trophies and Secrets, Extras are awarded when fishing and the requirements have been met. Unlike Trophies and Secrets, Extras are not shown or saved anywhere in the guide. They server as one-time rewards that can be fished based on different hidden requirements.

> [!WARNING] 
> THIS NEXT SECTION IS SPOILERS!! It is recommended you play the mod without knowing about how to get each Extra!

[All Extras can be found here!](https://github.com/wdiscute/starcatcher/tree/main/src/generated/resources/data/starcatcher/starcatcher/trophy)
