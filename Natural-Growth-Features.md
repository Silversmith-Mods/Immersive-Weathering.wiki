## Block Cracking

When brick blocks are exposed to intense heat from Fire or Lava, they will become their cracked variant. Cracks can spread from cracked blocks outwards, forming interesting crack formations along walls. Cracks are coded specifically so there is never a solid wall of [cracked blocks](Blocks#Cracked-Bricks): they will be spaced out. Many aspects of block cracking can be changed in the common config file, including how uniform cracks can be and whether they require air exposure to crack.

Using a pickaxe, you can manually crack any brick block, dropping a [brick item](Items#Assorted-Bricks) of the respective type. [Brick](Items#Assorted-Bricks) items can be used to repair cracked blocks; cracked blocks repaired this way will not naturally crack in the future.

![image](https://user-images.githubusercontent.com/81661263/170774162-626994ce-48c5-4f89-bf4f-147c1cdfde5f.png)
_[Cracked blocks](Blocks#Cracked-Bricks) and their respective [brick items](Items#Assorted-Bricks)_

![image](https://user-images.githubusercontent.com/4029511/196040372-5c1590ff-bb1a-4756-8a08-030697056a6c.png)
_A row of cracked bricks were added for the first three rows, the middle ones repaired with [brick items](Items#Assorted-Bricks) and left running for 10 hours: you can see cracks spreading upwards and across in a varied pattern but the repaired blocks have remained repaired_


***

## Moss Growth

Over time, moss will grow on stone blocks when exposed to air and nearby water, including when rain touches these blocks. For blocks with an existing mossy state, the block will be converted to its mossy variety.

Using a Flint and Steel on a mossable block will prevent it from growing moss. 

Using Shears on mossy blocks or moss overlays from Immersive Weathering will drop a [Moss Clump](Items#Moss-Clump) which can be used to apply moss to any block. 

Blocks that will be converted when mossed include:
* Cobblestone --> Mossy Cobblestone
* Stone Bricks --> Mossy Stone Bricks
* Stone --> Mossy Stone
* Bricks --> Mossy Bricks
* and all their respective stair & slab variants

Other blocks in the #immersive_weathering:mossable tag (which can be [[configured using a datapack|Customization]]) will grow a mossy covering instead.

![image](https://user-images.githubusercontent.com/81661263/170771005-054bc7e2-380c-4e0d-96fb-db5722f39dad.png)

![image](https://user-images.githubusercontent.com/81661263/170771652-37747173-b53d-41cd-af33-d20804e049ba.png)


***

## Rust

Both [Plate Iron & Cut Iron](Blocks#Plate-&-Cut-Iron) blocks have the ability to rust over time. However, unlike copper oxidization, rust depends on the level of moisture touching the block, not the amount of time it has existed in the world.

Vanilla Iron Blocks will not rust, as they are storage blocks, but Iron Doors, Iron Bars, & Iron Trapdoors will. Every rustable block can be waxed with Honeycomb or [Tallow](Items#Tallow), preventing it from rusting further & freezing it in the state of rust it is in.

Rusty doors & trapdoors have a special functionality, their level of rust affects the time they take to close. Exposed doors & trapdoors have a slight delay, Weathered ones have a longer one, & fully Rusted ones are toggle only, and do not close when unpowered.

If you want to repair rusted blocks, you're gonna have a problem, as you can only scrape the rust off Exposed iron blocks. Further rust levels are too damaged to salvage, paralleling real-life rust. However, you may smelt rusted blocks into single iron ingots to recoup some of what you spent on them. You can use [steel wool](Items#Steel-Wool) (Creative only) to scrape any level of rust, but there isn't an included crafting recipe for Steel Wool as it's intended to be a Creative Mode item.

Rustable blocks:
* Iron Door
* Iron Trapdoor
* Iron Bars
* new [Plate Iron](Blocks#Plate-&-Cut-Iron) blocks, stairs, and slabs
* new [Cut Iron](Blocks#Plate-&-Cut-Iron) blocks, stairs, and slabs

![image](https://user-images.githubusercontent.com/81661263/170778668-b965b97f-e770-40e5-ab07-5744afaa48ea.png)

![image](https://user-images.githubusercontent.com/81661263/170778323-b8dde378-2a9c-48c0-8135-07d9ac770250.png)
_[Plate Iron](Blocks#Plate-&-Cut-Iron) structure fully weathered after rain & a large amount of time_


***

## Regrowth

Grass*, Podzol, and other surface blocks (including Mycelium) will regrow Grass, Ferns, or other appropriate foliage (including Saplings in forest biomes on [Rooted Grass](Blocks#Rooted-Grass-Block)) over time. What grows over time in what biomes is configurable using the [datapack system|Customization]. See below for biome- and surface-specific block growths.


### Misc Regrowth
* Mycelium spread over Grass Blocks (can be changed in the [configs](Customization)) 
* Grass Blocks spread over Mycelium  (can be changed in the [configs](Customization)) 
* [Rooted Grass](Blocks#Rooted-Grass) will form in Grass Blocks around the Logs at the base of trees
* Rooted Dirt will form in Dirt around the Logs at the base of trees
* Rooted Dirt can grow Hanging Roots beneath and around it
* Grass grows into Tall Grass
* Ferns grow into Large Ferns
* Seagrass grows into Tall Seagrass


### Grassy Regrowth

| Biome      | Grows on Grass Blocks* |
|------------|--------|
| All Biomes | Grass |
| Plains | Dandelion, Azure Bluet, Oxeye Daisy, Cornflower, Pumpkin, Weeds |
| Sunflower Plains | Dandelion, Poppy, Azure Bluet, Oxeye Daisy, Cornflower, Sunflower |
| Jungle, Sparse Jungle | Dandelion, Fern, Melon |
| Bamboo Jungle | Bamboo Sapling, Fern, Melon |
| Badlands, Eroded Badlands, Desert | Dead Bush |
| Wooded Badlands, Savanna, Savanna Plateau, Windswept Savanna | Dead Bush | 
| Forest, Windswept Forest | Poppy, Lily of the Valley, Azure Bluet, Peony |
| Dark Forest | Red Mushroom, Brown Mushroom, Poppy, Rose Bush, and (very rarely) Carved Pumpkins on Dark Oak Fenceposts |
| Birch Forest, Old Growth Birch Forest | Weeds, Brown Mushroom, Dandelion, Lily of the Valley, Cornflower, Lilac |
| Flower Forest | Red, White, Orange, and Pink Tulips; Allium, Lily of the Valley, Peony, Lilac, Rose Bush | 
| Taiga, Snowy Taiga | Fern, Sweet Berry Bush |
| Old Growth Spruce Taiga, Old Growth Pine Taiga | Fern, Red Mushroom, Brown Mushroom |
| Swamp | Blue Orchid |
| Lush Caves | Azalea, Flowering Azalea |

*spreads from blocks in `#immersive_weathering:grass_spread_source` including by default Grass, Tall Grass, Weeds, Ferns, and Large Ferns, which means grass must grow first for these other things to appear


### Sapling Regrowth

| Biome | Grows on [Rooted Grass](Blocks#Rooted-Grass-Block) |
|-------|-----------------|
| Birch Forest, Old Growth Birch Forest | Birch Sapling |
| Forest, Windswept Forest, Flower Forest | Oak Sapling, Birch Sapling |
| Jungle, Sparse Jungle | Jungle Sapling |
| Taiga, Snowy Taiga | Spruce Sapling |
| Wooded Badlands, Savanna, Savanna Plateau, Windswept Savanna | Acacia Sapling |


### Soil Type Regrowth

| Soil Type | Grows |
|-----------|-------|
| Mycelium | Red Mushroom, Brown Mushroom |
| Podzol | Fern, Brown Mushroom |
| [Humus](Blocks#Humus) | Grass, Red Mushroom |
| [Vertisol](Blocks#Vertisol-&Cracked-Mud) | Dead Bush, Grass |
| [Cryosol](Blocks#Cryosol-&-Permafrost) | Fern, Sweet Berry Bush |
| [Cracked Mud](Blocks#Vertisol-&Cracked-Mud) in River biomes | Sugar Cane |
| [Fluvisol-and-Silt](Blocks#Fluvisol-&-Silt), if under Water | Seagrass |


### Coral Regrowth

Coral in Warm Ocean biomes will slowly regrow Fans of the appropriate type (and very occasionally a Wet Sponge).


### Nether Regrowth

| Surface Type | Grows |
|--------------|-------|
| Warped Nylium | Warped Roots, Warped Fungus, and occasionally Crimson Fungus |
| Crimson Nylium | Crimson Roots, Crimson Fungus, and occasionally Warped Fungus |
| Nether Wart Blocks | Weeping Vines |
| Warped Wart Blocks | Twisting Vines |

![image](https://user-images.githubusercontent.com/4029511/196570919-a426825f-8b0f-4ad6-9677-798f3fa6c2a5.png)
_A field of Warped Nylium in the Overworld, with Warped Roots, Warped Fungus, and the occasionally Crimson Fungus that have grown on it over time_


***

## Weeds

[Weeds](Blocks#Weeds) grow when your farmland hasn't been tended to for long periods of time, taking the place of crops in the farm. Weeds only grow when you have a lot of fully grown plants that haven't been harvested in a while, so as long as you tend to your farm every now and then, you should be good. You can also use [Mulch](Blocks#Mulch) or Rich Soil from Farmer's Delight or make a greenhouse for your crops by placing glass or another block above to prevent them entirely.

Which crops can be replaced with weeds over time is [configurable using datapacks](Datapack-System).

![image](https://user-images.githubusercontent.com/81661263/170794511-f02bff64-154f-42d1-87ee-32c14787ea6b.png)

![image](https://user-images.githubusercontent.com/81661263/170794757-47435b8f-a0b2-4a4d-8e53-f26bdce36cda.png)
_An untended garden after quite a while_


## Leaf Piles

[Leaf Piles](Blocks#Leaf-Piles) will slowly form under Leaves blocks and drop from decaying Leaves blocks. Humus will also slowly form underneath tall deciduous (Oak, Birch, Jungle, and Dark Oak) Leaf Piles and Podzol will slowly form underneath tall coniferous (Spruce) Leaf Piles. The drop rates are [configurable using Datapacks](Customization).


## Mud Drying

Mud placed in hot biomes will dry into [Cracked Mud](Blocks#Vertisol-&Cracked-Mud).


## Sapling Desiccation

Saplings placed in hot biomes or in the Nether have a small chance to die, turning into Dead Bushes.


***

## Icicles

[Icicles](Blocks#Icicles) [generate naturally in frozen peaks & ice spike biomes](World-Generation#Icicles) and also spawn under leaves in snowy biomes & in vast amounts in [Frosty Caves](World-Generation#Frosty-Caves), which are extremely dangerous because of how reactive icicles are.

![image](https://user-images.githubusercontent.com/81661263/170806243-1b983e94-d6b9-437e-b68e-eb20d1e22f96.png)
_A cottage with Icicles that have formed under the eaves_

![image](https://user-images.githubusercontent.com/81661263/170806890-62269643-a7ed-49f8-9d99-e15f1215a9ec.png)
_Frozen Spruce trees with [Icicles](Blocks#Icicles) formed under the Leaves_


## Frost

In cold biomes, you may see [Frost](Blocks#Frost) building up at night on Glass Blocks or on the Grass.

![image](https://user-images.githubusercontent.com/81661263/170807708-154dcf8a-b6fb-428b-9714-68fd1b6e5c97.png)


## Thin Ice 

[Thin Ice](Blocks#Thin-Ice) spreads over the surface of Water in snowy biomes and frozen oceans. Beware - it will crack and break when stepped on without Frost Walker or Feather Falling!


***

### Sand Mechanics

## Sandstorms

_New to IW 1.1.5+ for 1.19.2!_
If you are in a Desert biome and the world has Rain, the local weather will be a Sandstorm. When Stone Bricks, Cobblestone, or Stone have an unobstructed view of the sky, they can randomly be made [sandy](Blocks#Sandy-Blocks). If the mod attempts to make an already sandy block sandy, it will instead increase it to its high sandy state. It will also set its SAND_AGE state to a random number between 1 and 10.

![image](https://cdn.discordapp.com/attachments/866360475239710720/1039021284811603988/unknown.png)


## Sand Seeping

_New to IW 1.1.5+ for 1.19.2!_
If a [very sandy Stone Bricks, Cobblestone, or Stone block](Blocks#Sandy-Blocks) has air below it, it will randomly drop [Sand Piles](Blocks#Sand-Piles) out of itself, each one decrementing its sand age by one until it hits zero, at which point it no longer drops sand. Additionally, if any sandy block has a block below it that can be sandy, it has a 3/5 chance (per block position in the world) to transfer its sandy state downward to the block below it.

When a [Sand Pile](Blocks#Sand-Piles) more than one layer deep is on top of a block that can become sandy (Stone Bricks, Cobblestone, and Stone blocks)  it will randomly subtract one layer from itself, convert the block below it to its sandy form (single or double sandy with equal likelihood) with a random "sand age" between 0 and 4. From that point, normal sand layer falling kicks in, and for each sand age, it can drop a sand layer and reduce its sand age by 1 until it gets to 0 at which point it remains stable.


## Piling Sand

If a very [sandy Stone Bricks, Cobblestone, or Stone block](Blocks#Sandy-Blocks) has air below, it will randomly drop [Sand Piles](Blocks#Sand-Piles) out of itself, each one decrementing its sand age by one until it hits zero, at which point it no longer drops sand.

Over time a Sandstone (or Red Sandstone) block with Water above and space below it will drop [Sand Piles](Blocks#Sand-Piles).

![image](https://user-images.githubusercontent.com/4029511/196572942-8d6f88fc-c13f-4628-9f21-702c2ce9fbc2.png)
_[Sand Piles](Blocks#Sand-Piles) forming below Sandstone which has Water above it_

![image](https://cdn.discordapp.com/attachments/866360475239710720/1038672135620673556/unknown.png)


***

## Lightning Strikes

Lightning can be used to convert some blocks into others:
* Obsidian ---> Crying Obsidian
* Stone ---> Magma Block
* Magma Block ---> Lava

![image](https://user-images.githubusercontent.com/4029511/196043304-f91f9b7f-1dd7-45f9-9053-636c25e021dc.png)
_Converted Crying Obsidian, Magma Block, and Lava remaining after summoned Lightning strikes_

See also [Custom Generators](Custom-Generators) for other ways Immersive Weathering adds to generate specific block types.


## Vitrified Sand & Fulgurite

[Fulgurite and Vitrified Sand](Blocks#Vitrified-Sand-&-Fulgurite) have a chance to generate nearby when Lightning strikes Sand. Vitrified Sand can also generate when Sand is near Lava.

![image](https://user-images.githubusercontent.com/4029511/196042373-dd65c8a0-57b7-4eed-874a-5d938244670e.png)
_[Fulgurite formations and Vitrified Sand](Blocks#Vitrified-Sand-&-Fulgurite) and Fire remaining after a lightning strike in a Desert biome_

![image](https://user-images.githubusercontent.com/4029511/196042655-656390f7-3801-44e4-8d65-39a662d7bc63.png)
_Flowing Lava in a desert Biome showing surrounding formations of [Vitrified Sand](Blocks#Vitrified-Sand-&-Fulgurite), with some [Vertisol](World-Generation#Vertisol-&-Cracked-Mud) in the background_


## Ash & Soot

### Ash

When any block burns, it has a chance to turn into an [Ash Layer](Blocks#Ash).


### Soot

[Soot](Blocks#Soot) forms in thin layers on vertical surfaces above campfires.


## Magma Blocks

Lava can seep through Netherrack, creating Magma Blocks.