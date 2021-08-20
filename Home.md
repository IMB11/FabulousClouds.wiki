### Table of Contents
1. [How do I add cloud layers?](#how-do-i-add-cloud-layers)
2. [Can I change cloud height? If so, how?](#can-i-change-cloud-height-if-so-how)

## How do I add cloud layers?
Cloud layers are added by editing the `.minecraft/config/fabulous-clouds` config file. Here is the default config file that Fabulous Clouds will generate upon your first loading of the mod, or if you've deleted the config file:

```
{
    "vibrant_clouds": true,
    "vibrance_intensity": 1.0,
    "enable_default_cloud_layer": true,
    "cloud_layers": [
        {
            "offset": 64.0,
            "scale": 1.25,
            "speed": -1.0
        }
    ],
    "noise_clouds": true,
    "debug_noise_clouds": false,
    "offset_cloud_rendering": false
}
```

Screenshot of the default config in-game:
![](https://cdn.discordapp.com/attachments/750122839738286177/870362859350147202/2021-07-29_11.51.07.png)

The config states that clouds should change color based on the color of the fog (`vibrant_clouds`), should tint by the default amount (`vibrance_intensity`), and that the vanilla cloud layer should be rendered (`enable_default_cloud_layer`). (`noise_clouds`) enables the procedural cloud cover and (`debug_noise_clouds`) draws clouds.png on the debug screen. (`offset_cloud_rendering`) makes clouds that are higher than the default cloud layer render farther than normal. This option can be very laggy and should only be used if fog is disabled. It also adds a new cloud layer to be rendered (`cloud_layers`). The cloud layer is configured to be 64 blocks above the vanilla cloud layer (`offset`), be 25% bigger than normal clouds (`scale`), and move in the opposite direction to the normal cloud layer (`speed`). Here is another example: lets say you want to add a cloud layer 32 blocks above the normal cloud layer that moves in the same direction as the normal cloud layer, but twice as fast. First you would add a cloud layer with offset set to `32.0`. Then you would set the speed to `2.0`. The config file for that would look like so:

```
{
    "vibrant_clouds": true,
    "vibrance_intensity": 1.0,
    "enable_default_cloud_layer": true,
    "cloud_layers": [
        {
            "offset": 64.0,
            "scale": 1.25,
            "speed": -1.0
        },
        {
            "offset": 32.0,
            "scale": 1.0, // Scale does not matter for this example.
            "speed": 2.0
        }
    ],
    "noise_clouds": true,
    "debug_noise_clouds": false
}
```

In-game that config looks like this:
![](https://cdn.discordapp.com/attachments/750122839738286177/870361436944207932/2021-07-29_11.45.09.png)

Do consider that high scales can cause the clouds to not render properly.

## Can I change cloud height? If so, how?
Because of configurable cloud layers, Fabulous Clouds technically has configurable cloud height. You do it by disabling the vanilla cloud layer and replacing it with a cloud layer in the height you want it to be. Here is an example of what that would look like:

```
{
    "vibrant_clouds": true,
    "vibrance_intensity": 1.0,
    "enable_default_cloud_layer": false, // This will disable the default cloud layer, allowing you to replace it with your own cloud layer.
    "cloud_layers": [
        {
            "offset": 128, // This will set the cloud height to 256 blocks above sea level.
            "scale": 1.0, // Default cloud size.
            "speed": 1.0 // Default cloud speed and direction.
        }
    ],
    "noise_clouds": true,
    "debug_noise_clouds": false,
    "offset_cloud_rendering": false
}
```

The cloud height is noticeably higher: (and also noticeably cuts off at the end of your render distance)
![](https://cdn.discordapp.com/attachments/750122839738286177/870362168766382112/2021-07-29_11.48.12.png)