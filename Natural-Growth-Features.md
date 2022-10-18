(WIP; needs information pulled from other pages and more screenshots)

## Block Cracking

When brick blocks are exposed to intense heat from Fire or Lava, they will become their cracked variant. Cracks can spread from cracked blocks outwards, forming interesting crack formations along walls. Cracks are coded specifically so there is never a solid wall of [cracked blocks](Blocks#Cracked-Bricks): they will be spaced out. Many aspects of block cracking can be changed in the common config file, including how uniform cracks can be and whether they require air exposure to crack.

Using a pickaxe, you can manually crack any brick block, dropping a [brick item](Items#Assorted-Bricks) of the respective type. [Brick](Items#Assorted-Bricks) items can be used to repair cracked blocks; cracked blocks repaired this way will not naturally crack in the future.

![image](https://user-images.githubusercontent.com/81661263/170774162-626994ce-48c5-4f89-bf4f-147c1cdfde5f.png)
_[Cracked blocks](Blocks#Cracked-Bricks) and their respective [brick items](Items#Assorted-Bricks)_

![image](https://user-images.githubusercontent.com/4029511/196040372-5c1590ff-bb1a-4756-8a08-030697056a6c.png)
_A row of cracked bricks were added for the first three rows, the middle ones repaired with [brick items](Items#Assorted-Bricks) and left running for 10 hours: you can see cracks spreading upwards and across in a varied pattern but the repaired blocks have remained repaired_


***

## Moss Growth

Over time, moss will grow on stone blocks when exposed to air and nearby water, including when rain touches these blocks. Using a flint & steel on a mossable block will prevent it from growing moss.

Shearing mossy blocks or moss overlays from Immersive Weathering will drop a [Moss Clump](Items#Moss-Clump). 

For vanilla blocks with an existing mossy state, the block will be converted to its mossy variety. 

These include:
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

If you want to repair rusted blocks, you're gonna have a problem, as you can only scrape the rust off Exposed iron blocks. Further rust levels are too damaged to salvage, paralleling real-life rust. However, you may smelt rusted blocks into single iron ingots to recoup some of what you spent on them. You can use [steel wool](Items#Steel-Wool) (creative only) to scrape any level of rust, but there isn't an included crafting recipe for Steel Wool as it's intended to be a creative mode item.

Rustable blocks:
* Iron Door
* Iron Trapdoor
* Iron Bars
* new Plate Iron blocks, stairs, and slabs
* new Cut Iron blocks, stairs, and slabs

See also [Plate & Cut Iron](Blocks#Plate-&-Cut-Iron)

![image](https://user-images.githubusercontent.com/81661263/170778668-b965b97f-e770-40e5-ab07-5744afaa48ea.png)

![image](https://user-images.githubusercontent.com/81661263/170778323-b8dde378-2a9c-48c0-8135-07d9ac770250.png)
_Plate iron structure fully weathered after rain & a large amount of time_


***

## Regrowth

Grass*, Podzol, and other surface blocks (including Mycelium) will regrow grass, ferns, or other appropriate foliage (including Saplings in forest biomes on [Rooted Grass](Blocks#Rooted-Grass-Block)) over time. What grows over time in what biomes is configurable using the [datapack system|Customization]. See below for biome- and surface-specific block growths.

Mycelium will also spread over grass blocks and vice versa (which can be changed in the [configs](Customization)), and Grass also grows into Tall Grass and Ferns into Large Ferns. Rooted Dirt can also grow Hanging Roots beneath and around it.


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

*spreads from blocks in #immersive_weathering:grass_spread_source including by default Grass, Tall Grass, Weeds, Ferns, and Large Ferns, which means grass must grow first for these other things to appear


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
| [Humus](Blocks#Humus) | Grass, Red Mushroom |
| Podzol | Fern, Brown Mushroom |
| Mycelium | Red Mushroom, Brown Mushroom |


### Coral Regrowth

Coral in warm ocean biomes will slowly regrow fans of the appropriate type (and very occasionally a wet sponge).


### Nether Regrowth

| Surface Type | Grows** |
|--------------|-------|
| Warped Nylium | Warped Roots, Warped Fungus, and occasionally Crimson Fungus |
| Crimson Nylium | Crimson Roots, Crimson Fungus, and occasionally Warped Fungus |
| Nether Wart Blocks | Weeping Vines |
| Warped Wart Blocks | Twisting Vines |

**These things grow regardless of dimension


***

## Weeds

[Weeds](Blocks#Weeds) grow when your farmland hasn't been tended to for long periods of time, taking the place of crops in the farm. Weeds only grow when you have a lot of fully grown plants that haven't been harvested in a while, so as long as you tend to your farm every now and then, you should be good. You can also use [Mulch](Blocks#Mulch) or Rich Soil from Farmer's Delight or make a greenhouse for your crops by placing glass or another block above to prevent them entirely.

Which crops can be replaced with weeds over time is [configurable using datapacks](Datapack-System).

![image](https://user-images.githubusercontent.com/81661263/170794511-f02bff64-154f-42d1-87ee-32c14787ea6b.png)

![image](https://user-images.githubusercontent.com/81661263/170794757-47435b8f-a0b2-4a4d-8e53-f26bdce36cda.png)
_An untended garden after quite a while_


## Leaf Piles

[Leaf Piles](Blocks#Leaf-Piles) will slowly form under Leaves blocks and drop from decaying Leaves blocks at [configurable rates](Customization). Humus will also slowly form underneath tall deciduous (Oak, Birch, Jungle, and Dark Oak) Leaf Piles and Podzol will slowly form underneath tall coniferous (Spruce) Leaf Piles.


## Rooting

Rooted Dirt will form slowly in Dirt beneath the Logs at the base of trees over time.

(WIP: Roots growing from rooted blocks)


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

Spreads over the surface of water in snowy biomes and frozen oceans. (WIP: For now, see [Thin Ice](Blocks#Thin-Ice))


***

## Piling Sand

Over time a Sandstone (or Red Sandstone) block in the rain with air below it will drop [Sand Piles](Blocks#Sand-Piles).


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