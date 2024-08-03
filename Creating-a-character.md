In order for a character to properly function in-game, there are a few steps:

1. Create & import a character model from another software (ie. Blender)
2. Create an animator & animations for the model
3. Add a recolorable material to the model
4. Add a Character Properties script

Voila! That's all it takes (mostly). A couple of these are exceedingly simple. Let's walk through it...

# Step 1: Importing a character model
Unfortunately, I'm not going to teach you how to model a character, so I'm going to assume you know how to do that. To cut it short, you just need a character that is rigged.

I've created a scene in `KART SDK/Scenes` called `CharacterCreator` to make the creation process a little nicer. It is essentially just a scene that contains seat references for both vehicle types. In this scene, drag and drop your character's model. If you notice your character is facing the wrong direction or is incorrectly scaled, be sure to fix that in your modelling software before continuing. (Alternatively, you can simply adjust the rotation as a child of an empty parent object.)

# Step 2: Creating animator & animations
Somewhere in/near the root of your character, make sure there's an Animator component on your imported character asset. If there isn't one, add one.

![image](https://github.com/user-attachments/assets/205f1690-fb45-45c3-b0de-8bebed7eca9d)

We'll cover the necessary animations in a different article, but for now you're done with this step!

# Step 3: Recolorable material
On your character model, you'll need to add a recolorable material. To do this, you'll have to create one. Simply right click in your project view and navigate to `Create > Material`.

![image](https://github.com/user-attachments/assets/d898922f-0a20-49d5-879a-d54bb5f9c3c6)

You'll need to assign a recolorable shader to the material after it's created; select your material and search for "Recolorable" in the shader menu at the top.

![image](https://github.com/user-attachments/assets/6eacabf9-7111-40db-9feb-165d004b849d)

After the shader is applied, you'll have a basic PBR material with a color map. Drag and drop this material to your character's model, and it should apply properly. Now, in the material, you can set up your character's textures and color map. You can test the color map by messing with the primary and secondary colors. For more info on how recolorable materials work, [click here](https://github.com/EikoBiko/KART-SDK/wiki/Recolorable-Materials).

# Step 4: Creating character properties

After your character has the proper material and Animator, we need to assign them to the Character Properties. To do this, add a Character Properties component to the **root object** of your character. This component is how the game locates your materials and animations on your racer, if this component isn't in the root of your character, it won't work.

![image](https://github.com/user-attachments/assets/f3843d22-3ed9-462b-83e2-5cc1fd7e10fe)

In the Character Properties component, you'll need to assign your Animator and Mesh Renderer. To do this, you can simply drag & drop the objects that contain these things to both respective slots. You likely created the Animator, so that should be easy to locate. The Mesh Renderer will be attached to the model object itself. 

**Note: If your character has multiple materials, the first material must be the recolorable one. You can swap the order of the materials in the Mesh Renderer.**

After you've successfully assigned both properties, we can move onto the animations section!