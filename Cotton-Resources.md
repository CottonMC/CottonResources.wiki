Cotton Resources provides mod authors with a selection of different blocks and items that are commonly used. We did all the work for you, there are finished high-quality textures, incredibly structured JSON files and stunning crafting recipes. Even ore gen is handled by us. And we will add whatever you need to Minecraft at runtime! And the best thing about them: We will also handle pesky duplicates; there won't be two different copper ingots that can do the exact same things but have different textures.
All you have to do to use them is to follow our 3-step guide below:

## Using an Item From Cotton Resources:
### 1. Request it
Let's say you want to use copper_ingot in your mod. For this example, we will assume that you want to store it your main mod class. Of course, you can also do this from any other function that is called at init.
```
public static Item copperIngot;

@Override
public void onInitialize() {
    copperIngot = CottonResources.requestItem("copper_ingot");
    //...
}
```
### 2. Use it
Now that Cotton Resources knows that you want to use copper_ingot it will make sure that it and some default recipes are added to minecraft. You can now acces it in you json files (e.g. crafting recipes) by using "cotton:copper_ingot".
### 3. Profit!

## Using a Block From Cotton Resources:
### 1. Request it
Let's say you want to use copper_ore in your mod. For this example, we will assume that you want to store it your main mod class. Of course, you can also do this from any other function that is called at init.
```
public static Block copperOre;

@Override
public void onInitialize() {
    copperOre = CottonResources.requestBlock("copper_ore");
    //...
}
```
### 2. Use it
Now that Cotton Resources knows that you want to use copper_ore it will make sure that it, some default recipes, and it's BlockItem are added to minecraft. You can now acces it in you json files (e.g. crafting recipes) by using "cotton:copper_ore".
### 3. Profit!

## Supported Item and Blocks
Down here is a list of all blocks and items we currently support. This is an evergrowing list, so make sure to check back frequently.

### Items

Name | Group | Description | Since Version
--- | --- | --- | ---
copper_ingot |  | Copper is a weak metal with superior electric conductivity. It is commonly used to produce wires. | v.0.0.1


### Blocks
Name | Group | Description | Since Version
--- | --- | --- | ---