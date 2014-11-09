# Table of Contents

* [Introduction](#introduction)
* [Tutorial](#tutorial)
* [Creating Sponges with Factorymod](#creating-sponges-with-factorymod)
* [Bastion Field Radius](#bastion-field-radius)
* [Warm-up Time and Maturity](#warm-up-time-and-maturity)
* [Damage to Bastion Blocks](#damage-to-bastion-blocks)
* [Placements that Bastion does not Affect](#placements-that-bastion-does-not-affect)
* [List of Commands](#list-of-commands)

# Introduction

Bastion is a mod that allows the creating a special type of block that prevents those not part of the [Citadel Group](https://github.com/drjawa/Introduction-to-Civcraft/wiki/Citadel:-A-Guide-to-Protecting-Your-Legos#group-reinforcement) placing blocks within the 10 block circle above the bastion block and up to sky limit from placing blocks within the field. Bastions are sponge blocks in-game and are very expensive to manufacture. It is highly recommended to purchase blocks since the initial required investment for making Bastions is very high. Sponge blocks are made with [Factorymod](https://github.com/ttk2/FactoryMod/wiki).

Bastion prevents activating TNT, placing blocks, placing water, uses pistons to push blocks, and using dispensers to dispenser water and lava into the field. Bastion stops the flow of water and lava from getting into the field.

> **Note:** Bastion disables ender pearl teleportation for those within the field that are not part of the group the bastion block is reinforced to.

# Tutorial

Using Bastion requires familiarity with Citadel, specifically [group reinforcement](https://github.com/drjawa/Introduction-to-Civcraft/wiki/Citadel:-A-Guide-to-Protecting-Your-Legos#group-reinforcement). You can privately reinforce sponges, but it is ill advised as you would not be able to configure who can place blocks within the field radius.

## Creating Bastion Fields

1. Bastion blocks are represented by sponge blocks in game. Place the sponge block and reinforce it with with `/ctr group group-name`. 
1. Next, type `/bsb` and right click on the reinforced sponge block. The bastion field is now active and beginning the maturing process.
1. New bastion fields undergo a maturing process. During this process they function, but are more vulnerable to block placements. So they take more damage. The maturing process takes **24 hours**. For more information on maturity see [Warm-up Time and Maturity](#warm-up-time-and-maturity).

# Creating Sponges with Factorymod

In order to create a sponge you must be familiar with [factorymod](https://github.com/ttk2/FactoryMod/wiki) or more specifically [how to create and operate a factory](https://github.com/ttk2/FactoryMod/wiki#tutorial).

> **Note:** Bastions are expensive to make so it is highly advised to purchase the bastions from those that already have them. 

 **Bastion Factory** - 64 Silicon Tetranitratobihydrotrioxycarbon, 64 Smaragdus, 8 Flooring, 8 Framing, 8, Gearbox, 8 Base, 8 walls

      32 Bastions for 16 Silicon Tetranitratobihydrotrioxycarbon, 2 Smaragdus, 16 Rations, 1 Flooring, 1 Framing, 1 Gearbox, 1 Base, 4 Walls, 1 Objet d'art using 1 Charcoal

TODO: Add nice table showing which factories are required, what they cost, and how much to perform one run for each required ingredient.

# Bastion Field Radius

The bastion field has a radius of 10 around the bastion starting_above_ the bastion block up to sky limit. Bastion blocks do not protect the y-level they are placed on nor the y-levels below the block.

> **Note:** It is recommended to place the bastion on bedrock and protect the bastion block with diamond reinforced obsidian. This will make it so that any attacker will have to place blocks to break the field instead of breaking the bastion block normally.

TODO: Add picture of the bastion field radius.

# Warm-Up Time and Maturity

A bastion block takes **24 hours** to mature. While it is maturing, the block takes more damage from block placements, making it more vulnerable.

## Damage to Bastion Blocks

Bastion blocks that are still maturing are significantly more vulnerable because they take even more damage from a block placement. Mature bastions are limited in the amount of damage they can take. Finally, whenever a bastion block is damaged, it's total reinforcements are reduced.

There are two ways to attack a bastion. The most damaging is by breaking the block until its reinforcements run out. The second is to place blocks anywhere within the bastion field. Each placement reduces the reinforcements of the bastion block, which will, eventually, break the block.

### Maturing Bastion Blocks

Damage to maturing bastion blocks can be calculated as followed:

> `(finalScaleFactor - startScaleFactor)*t/warmUpTime+startScaleFactor)`
>
>startScaleFactor = 100
>
>finalScaleFactor = 0.2
>
>warmUpTime = 86400000 seconds

Replace _t_ with the amount of time remaining for maturity. (TODO: Add average remaining reinforcements for "reinforced excellently, decently, well, and poor" per reinforcement material)

### Mature Bastion Blocks

|Material||Time to Break Bastion Field†|
|--------|------------|---------------------------|
|Diamond ||5 hours                    |

>† This is breaking the bastion block by _placing_ blocks. The bastion block can also be broken normally by breaking the block until its reinforcement is broken..


# Placements that Bastion does not Affect

* Bonemeal

# List of Commands

|Name                                                                                      |Usage|
|------------------------------------------------------------------------------------------|-----|
|Clicking a block inside a Bastion field tells you if you have access or maturity time     |/bsi |
|When a Bastion block is clicked remove the bastion field while maintaing the reinforcement|/bsd |
|Changes all bastion modes to normal                                                       |/bso |
|Any reinforced target sponge block will become a Bastion Block                            |/bsb |