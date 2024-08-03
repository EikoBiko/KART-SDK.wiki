In order for a character to properly function in-game, there are a few steps. Here are the steps:

1. Create & import a character model from another software (ie. Blender)
2. Create an animator & animations for the model
3. Add a recolorable material to the model
4. Add a Character Properties script
5. Turn the character into a prefab

Voila! That's all it takes. A couple of these are exceedingly simple. Let's walk through it.

# Step 1: Importing a character model
Unfortunately, I'm not going to teach you how to model a character, so I'm going to assume you know how to do that. To cut it short, you just need a character that is rigged.

I've created a scene in `KART SDK/Scenes` called `CharacterCreator` to make the creation process a little nicer. It is essentially just a scene that contains seat references for both vehicle types. In this scene, drag and drop your character's model. If you notice your character is facing the wrong direction or is incorrectly scaled, be sure to fix that in your modelling software before continuing. (Alternatively, you can simply adjust the rotation as a child of an empty parent object.)

# Step 2: Creating animator & animations
Somewhere in/near the root of your character, add an Animator component. If you imported your character with animations, this might be done automatically for you.

