### 
The mod is highly configurable and includes many ways to customize it. Here is explained how to do it

# Configs

* Many aspects of the mod can be toggled or disabled. This is mostly handled by configs.
* To edit these you can either do it manually with a text editor or install _Configured_ or _Cloth Config_ to do it from the ingame menus
* All configs are commented with a description that explain what they do so I wont need to explain those here

# Datapack

* Two macro systems (**block growths** and **fluid generators**) which are part of the core of Immersive Weathering are fully Data-Driven and thus entirely customizable

* If you aren't familiar datapacks are a powerful Vanilla tool are a way of exposing in-game internals through an easy to use interface that allows players to change many aspects of the game through simple text (.json) files. Datapacks are the server side equivalent of resource packs
* Making simple datapacks is very easy and if you have never done it there are many tutorials online but in short it's just a matter of creating a folder and fill it up with text files in the right location.
* To view the base mod builtin datapack simply open the mod jar with WinRar and navigate do that data folder. You could then directly copy that and create your own datapack starting from it. Remember however to only keep the files you edited there.

* Here we'll view each individually going in depth into what each entry of these json file is for and means. Jsons will often have optional values, these will be denoted with **[o]**
* Note that not every single variation will be touched so you might still want to refer to the mods builtin datapack [here](https://github.com/AstralOrdana/Immersive-Weathering/tree/1.18.2-Multiloader/common/src/main/resources/data/immersive_weathering)


## Fluid Generators

* Located in `data/fluid_generators`
* These jsons are used to define custom fluid behaviors
* In particular you will be able to create new cobble-generator-like behaviors for any arbitrary fluid or condition
* As follow is an example of a basic fluid generator
```
{
  "adjacent_blocks": {
    "sides": [
      {
        "block_state": {
          "Properties": {
            "bites": "0"
          },
          "Name": "minecraft:cake"
        },
        "predicate_type": "minecraft:blockstate_match"
      }
    ],
    "up": {
      "block_state": {
        "Name": "minecraft:glass"
      },
      "predicate_type": "minecraft:blockstate_match"
    }
  },
  "fluid": "minecraft:lava",
  "generate": {
    "Name": "minecraft:acacia_log",
    "Properties": {
      "axis": "y"
    }
  }
}
```
* Below is a more detailed list of all the possible parameters
* `type`: can be either `target_self`, used for behavior where the fluid itself will turn into something else or `target_other` where the fluid will instead make a neighboring block turn into something else
* `fluid`: the fluid which will have this behavior
* `generates`: what blockstate will be placed
* `adjacent_blocks`: exclusive to the _target_self_ type. Contains a map of _rule tests_ (from vanilla, see its official wiki) whose keys can be `sides`, `up`, `down` or `any`. In practice these will be checks that will be run on thei neighboring blocks and will determine if this behavior will generate or not. Note that sides and any are not a single object but a list of rule tests which will all have to be met
* `target`: exclusive to the _target_other_ type. Contains a rule test that will determine which block this behavior targets
* [o] `additional_checks`: contains a list of _position tests_ (see block growth section) which can add additional checks to this behavior
* [o] `priority`: self explanatory, allows some behavior to run before others in case both conditions are met

## Block Growths

* Located in `data/block_growths`
* These jsons are used to define custom tick behaviors that blocks can run. These can for example happen from random tick, rain tick, lightning strike...
* In a nutshell block growths are certain behavior which mainly happen at random and which cause other block to get placed/ replaced from an original source block which has run this behavior


* Be warned this section will go very in depth since it will try to cover as much of this system as possible.





