This article assumes you've already created a [character](https://github.com/EikoBiko/KART-SDK/wiki/Creating-a-character). 

# Animations

**Disclaimer: I fully expect this to be the most bothersome part of the process. Hopefully in the future I can create some basic rigs that people can fit their own characters to, but for now you'll have to figure out the animations on your own.**

For compatibility for kart-type vehicles as well as bike-type vehicles, characters need two sets of animations. You can create these animations manually within Unity using the Animation window, or alternatively you can import them from another software, like Blender. You will need both sets of animations to match up with their respective templates. If you wish to animate within Unity, you can find seating templates in the scene `KART SDK > Scenes > CharacterCreator`. If you wish to animate within Blender, there will be files provided for that as well.

If you are sticking to a basic animation set for your character, here is a list of animations you'll need to create.

* Seated (driving straight)
* Steer left
* Steer right
* Boost
* Spinout
* Throw Forward
* Throw Backward

Remember, you'll need to make these for both the kart and bike seating positions. Once all the animations are complete, you can move on to the next section.

# Animation Controllers

Characters' animations are driven by things called Animation Controllers, which exist within their Animator component. In order to have the animations play at the proper time, we'll need to create a Controller. Below there are two guides; one for a basic setup, and one for a more advanced breakdown.

## Basic Controller setup

Rather than create a new Animation Controller, you can actually use one I've supplied and simply replace the animations with your own. To do this, right click in the Project view and go to `Create > Animation Override Controller`.

![image](https://github.com/user-attachments/assets/a5dadbc1-31f0-481a-8deb-6de9e252121a)

Select the Simple Character in the Controller menu at the top. Then, you can simply supply the required animations for each listed animation.

![image](https://github.com/user-attachments/assets/28f12f59-4ebc-4410-89dd-f2d4343844c5)

After you are done, you can skip to [the end of this article](https://github.com/EikoBiko/KART-SDK/wiki/Setting-up-character-animations#adding-the-controller).


## Advanced Controller setup
**Note: This section is intended for people who are familiar with Unity.** If you're interested in making a brand new character controller, I recommend just copying and pasting the Simple Character controller, if even just to keep the variables from them. Here's what they all do:

| Type | Variable | Description |
|---|---|---|
| Float | Forward Speed | Reflects how fast the racer is going in the forward direction; will be negative if going backwards. |
| Float | All Speed | Reflects how fast the racer is going in any direction. |
| Float | Steering | -1 if steering left, +1 if steering right. 0 if not steering. |
| Boolean | Drift Left | Is true while racer is drifting left. |
| Boolean | Drift Right | Is true while racer is drifting right. |
| Boolean | Spinout | Is true while racer is spinning out. |
| Trigger | Boost Start | Triggers when a boost begins. |
| Boolean | Boosting | Is true while the racer is boosting. |
| Trigger | Bump | Currently unused. |
| Boolean | Kart Mode | Is true when the racer is driving a kart; used to select the kart branch of the animation controller. |
| Boolean | Bike Mode | Is true when the racer is driving a bike; used to select the bike branch of the animation controller. |
| Trigger | Throw Forward | Triggers when the racer throws an item forward. |
| Trigger | Throw Backward | Triggers when the racer throws an item backward. |
| Trigger | Item Hit | Triggers when the racer hits another racer with an item. |

The only real restriction the blend tree should have as far as setup, is that the entry should lead to a state with branching paths for the kart and bike poses, using the Kart Mode and Bike Mode booleans. Like this:

![image](https://github.com/user-attachments/assets/d08f7963-2019-46a9-a160-ac2a68aa7662)

I leave the rest in your capable hands!

# Adding the Controller

After you've created your Controller or Override Controller, you can place it on your character's Animator component.

![image](https://github.com/user-attachments/assets/3fb7c5a9-c3f2-416b-87e4-65ca061fa3ca)
