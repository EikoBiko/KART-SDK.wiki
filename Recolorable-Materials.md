Recolorable materials are used especially for vehicles and racers to show off the player's chosen colors. The materials are built with a shader which has two color values for the player's chosen primary and secondary colors. In addition to these colors, they also require two textures: a base texture, and a color map. To understand these two textures, take a look at the following images:

| Base Texture | Color Map | Result |
|---|---|---|
|<img src="https://github.com/user-attachments/assets/7c16dd7b-6e55-49a2-a6a9-a3782b485081" width=128px height=128px>|<img src="https://github.com/user-attachments/assets/3462ae0c-dd13-4310-ba70-6d8e8a281882" width=128px height=128px>| <img src="https://github.com/user-attachments/assets/9d4119d3-cfc1-4084-b18c-f7a690e4a18a" height=128px>|

For this model, the body and limbs are mapped to the right of the texture, so they are on the color map. The left side of our texture is for eyes and cheek, so we left it transparent on the color map because we don't want to add color to those. Simply put:

* The Base Texture is the texture before color is applied; all parts that are meant to be colored should probably be grayscale.
* The Color Map is a guide for how the texture should be colored. Black = "add primary color", white = "add secondary color", transparent = "don't add color".

That gives us the following:

| Primary Color | Secondary Color |
|---|---|
| ![dude136a](https://github.com/user-attachments/assets/4a9360d8-7493-4913-a499-5174fdefe410) | ![dude136b](https://github.com/user-attachments/assets/26876f51-2ee4-4693-8167-d383ff796e2e) |



## Creating your own shaders
**Note: This is for more technical folks who are interested in making their own shaders:**

Under the hood, the color values are called `_PrimaryColor` and `_SecondaryColor`. The base Texture2D is called `_Main` and the color map associated is also a Texture2D called `_ColorMap`. In theory, you should be able to create your own recolorable material shaders by using property references with the same names. Feel free to take a peek inside the shader graph for the recolorable shader and see how the color mapping works!