# Mirror

Mirror is a minecraft map for 1.12 where you survival in a world where nothing is generated yet.

## table of contents
* [installation](#installation)
* [starting](#starting)
* [biomes](#biomes)
* [units](#units)
* [materials](#materials)
* [items](#items)
* [buildings](#buildings)

## installation
To install mirror, you need to have acces to the world files. If you are in singleplayer you can find your saves in %appdata%/.minecraft/saves (try win + r). If there is no folder called .minecraft in appdata you may have changed its location, then you know where it is. If you are hosting a multiplayer server than you should look for a `world` folder in the root of your server.

Now just drag the `mirror` folder inside saves.

If you want to install mirror inside a existing world, make sure it is at least 10 blocks heigh and the whole world is made of barrier blocks. You can generate such world by making a super flat world and using this preset: `3;10*minecraft:barrier;2;`. Once you have a world ready download the data pack from here and place it inside your world folder. When thats done type `/reload` in your world to load the assets for mirror. Then go to your spawnchunks and type `/function mirror:setup/crafting` to place the command blocks used for crafting inside your world. Then type `/function mirror:setup` and the game will begin.

## Starting
When you first join the world you'll be given some items. You'll get a [core](#core), a [generator](#generator), a [constructor](#constructor) and 9 times a [foundation](#foundation). You also get a [mining tool](#mining-tool) and a [monitor](#monitor).

## biomes
There are different biomes in mirror.
### default
The default biome is the most common biome in the world.
* 50% organic fiber
* 20% compressed organic fiber
* 7% Aluminumoxide
* 5% [Titanium](#titanium)
* 3% copper
* 2% Iron
* <1% Silicone
* <1% Nickel
* <1% Plutonium

### forest
In this biome there is a chance of generating a Silicone spike
* 50% compressed organic fiber
* 20% Silicone spike
* 20% titanium
* 10% copper

### mountains
* 50% stone
* 30% tin
* 7% dark matter
* 5% titanium
* 3% copper
* 2% lead
* <1% silicone
* <1% plutonium
* <1% dark matter

## units
### oxygen
You'll need oxygen to breath and survive. If you run out of oxygen you begin to take damage. Your consumption will go faster when you run out of [power](#power). To get oxygen you can stand inside a radius of 6 blocks of your [core](#core).

### power
Power is used in buildings, but the player also needs it to generate terain and keep hunger down. If you run out of power your [oxygen](#oxygen) will go down faster.

## materials

### Organic Fiber
![material](https://rster2002.github.io/f/crafting%20recipies/materials/organic_fiber.PNG)

Organic Fiber is the most commen found material in mirror.

### Compressed Organic Fiber

![material](https://rster2002.github.io/f/crafting%20recipies/materials/conpressed_organic_fiber.PNG)

Mainly used to power the [generator](#generator)

### tin

![material](https://rster2002.github.io/f/crafting%20recipies/materials/tin.PNG)

Used in crafting. Can be found in almost every [biome](#biomes).

### titanium

![material](https://rster2002.github.io/f/crafting%20recipies/materials/titanium.PNG)

Used to make foundations and other stuff.

### plutonium

![material](https://rster2002.github.io/f/crafting%20recipies/materials/plutonium.PNG)

Used to power a nuclear reactor.

### silicone

![material](https://rster2002.github.io/f/crafting%20recipies/materials/silicone.PNG)

Used to craft [solar pannel](#solar-pannel)


## items
### monitor
You'll get this items when you first join the world. When you hold it in your hand it will show you how much oxygen (indicated with O2) and power (indicated with V) you have.

### mining tool
This is the first mining tool you get. It can only mine weak minerals

### titanium ingot
![recipe](https://rster2002.github.io/f/crafting%20recipies/titanium%20ungot.PNG) -> ![recipe](https://rster2002.github.io/f/crafting%20recipies/crafted/titanium_ingot.PNG)

This item is used for crafting.

### anti matter
![recipe](https://rster2002.github.io/f/crafting%20recipies/anti_matter.PNG) -> ![recipe](https://rster2002.github.io/f/crafting%20recipies/crafted/anti_matter.PNG)

Used to craft the warp platform and warp cell.

### warp cell
![recipe](https://rster2002.github.io/f/crafting%20recipies/warp_cell.PNG) -> ![recipe](https://rster2002.github.io/f/crafting%20recipies/crafted/warp_cell.PNG)

Used to travel at warp speed.

### interstellar warp cell

Used to travel at lightspeed to far locations. These can't be crafted but can be bought at space stations.

## buildings
### core
This is the center of your base. Here you can get [oxygen](#oxygen) and replenish [power](#power) if there is power inside the core

### foundation
![recipe](https://rster2002.github.io/f/crafting%20recipies/foundation.PNG)

Needed to place buildings on.

### generator
Used to generate power using [Compressed Organic Fiber](#compressed-organic-fiber)

### solar pannel
![recipe](https://rster2002.github.io/f/crafting%20recipies/solar%20pannel.PNG)

This building generates power during day time.

### battery
![recipe](https://rster2002.github.io/f/crafting%20recipies/battery.PNG)

Used to store power that the core can't store.

### storage
![recipe](https://rster2002.github.io/f/crafting%20recipies/storage.PNG)

Used to place materials on.

### tesla
![recipe](https://rster2002.github.io/f/crafting%20recipies/tesla.PNG)

Used to harm mobs in its radius. When it shoots it uses 1 unit of power per mob.

### warp platform
![recipe](https://rster2002.github.io/f/crafting%20recipies/warp_platform.PNG)

Used to travel at warp speed.