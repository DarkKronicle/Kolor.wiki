# Overlays

Minecraft uses a 16x16 texture to reference all overlays. By default there are only a couple of these pixels that are [used in game](https://github.com/DarkKronicle/Kolor/blob/main/assets/VanillaOverlayLocations.md). Kolor adds more options to customize overlays. Overlays include hit color, TNT flash, Creeper flash, and a few more.

## Customize

To change the colors include the file [overlay.png](https://github.com/DarkKronicle/Kolor/blob/main/assets/overlay_inverted.png) in a resourcepack at `~assets/Kolor/color/overlay.png`. Reference the list later in the file for more detailed information on what each pixel does. 

## Pixels

Coordinates in this list will start from the top left corner as (0,0). Bottom right corner is (15,15).

The first 8 y values are all red by default. This is hit color. To change all entities hit color you can recolor all of this to the same color that you want hit colors to be. 

### Hits

Each pixel represents a different hit color.

|   X |   Y | Entity           |
|-----|-----|------------------|
|   0 |   0 | Other            |
|   1 |   0 | Player           |
|   2 |   0 | Axolotl          |
|   3 |   0 | Bat              |
|   4 |   0 | Blaze            |
|   5 |   0 | Bee              |
|   6 |   0 | Blaze            |
|   7 |   0 | Cat              |
|   8 |   0 | Cave Spider      |
|   9 |   0 | Chicken          |
|  10 |   0 | Cod              |
|  11 |   0 | Cow              |
|  12 |   0 | Creeper          |
|  13 |   0 | Dolphin          |
|  14 |   0 | Donkey           |
|  15 |   0 | Drowned          |
|   0 |   1 | Elder Guardian   |
|   1 |   1 | Ender Dragon     |
|   2 |   1 | Enderman         |
|   3 |   1 | Endermite        |
|   4 |   1 | Evoker           |
|   5 |   1 | Fox              |
|   6 |   1 | Ghast            |
|   7 |   1 | Giant            |
|   8 |   1 | Glow Squid       |
|   9 |   1 | Goat             |
|  10 |   1 | Guardian         |
|  11 |   1 | Hoglin           |
|  12 |   1 | Horse            |
|  13 |   1 | Husk             |
|  14 |   1 | Illusioner       |
|  15 |   1 | Iron Golem       |
|   0 |   2 | Llama            |
|   1 |   2 | Magma Cube       |
|   2 |   2 | Mule             |
|   3 |   2 | Mooshroom        |
|   4 |   2 | Ocelot           |
|   5 |   2 | Panda            |
|   6 |   2 | Parrot           |
|   7 |   2 | Phantom          |
|   8 |   2 | Pig              |
|   9 |   2 | Piglin           |
|  10 |   2 | Piglin Brute     |
|  11 |   2 | Pillager         |
|  12 |   2 | Polar Bear       |
|  13 |   2 | Pufferfish       |
|  14 |   2 | Rabbit           |
|  15 |   2 | Ravager          |
|   0 |   3 | Salmon           |
|   1 |   3 | Sheep            |
|   2 |   3 | Shulker          |
|   3 |   3 | Silverfish       |
|   4 |   3 | Skeleton         |
|   5 |   3 | Skeleton Horse   |
|   6 |   3 | Snow Golem       |
|   7 |   3 | Spider           |
|   8 |   3 | Squid            |
|   9 |   3 | Stray            |
|  10 |   3 | Strider          |
|  11 |   3 | Trader Llama     |
|  12 |   3 | Tropical Fish    |
|  13 |   3 | Turtle           |
|  14 |   3 | Vex              |
|  15 |   3 | Villager         |
|   0 |   4 | Vindicator       |
|   1 |   4 | Wandering Trader |
|   2 |   4 | Witch            |
|   3 |   4 | Wither           |
|   4 |   4 | Wither Skeleton  |
|   5 |   4 | Wolf             |
|   6 |   4 | Zoglin           |
|   7 |   4 | Zombie           |
|   8 |   4 | Zombie Horse     |
|   9 |   4 | Zombie Villager  |
|  10 |   4 | Zombified Piglin |

### Other

The default pixel where every entity references is (0, 15). Changing this changes the color of many different entities.

Creeper flashing is from (7-15, 14)

TNT Flash is (0, 13) when not on flash, and (15, 13) when flash.

## Troubleshooting

If every entity is white or doesn't match the color you specified it is probably because of a shader. In vanilla the alpha texture of `overlay.png` is inverted (i.e. 70% opacity in the texture is 30% opacity in game). Kolor changes this, but if you're using custom shaders there may be a conflict. You can use [this overlay image](https://github.com/DarkKronicle/Kolor/blob/main/assets/overlay_vanilla.png) instead that has inverted opacities. Another solution would be to alter shaders in game. 

In shader files that include `overlayColor` it should include a line like
```
color.rgb = mix(overlayColor.rgb, color.rgb, overlayColor.a)
```

To fix it change it to:
```
color.rgb = mix(overlayColor.rgb, color.rgb, 1 - overlayColor.a)
```