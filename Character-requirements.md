In order for a character to properly function in-game, there are a few requirements. Namely, the character must exist as a prefab, and the prefab must be packed into a Racer object, which contains all the racer's info.

# Prefab Requirements

1. The character must be contained within a prefab.
2. The prefab must have a Character Properties script at the root object.
3. The prefab must be packed into a Racer object (right click project view and Create > Racer).

# Racer Requirements

<img align="left" src="https://static.wikia.nocookie.net/c__/images/c/cf/JAPQoute.png/revision/latest?cb=20120925090301&path-prefix=cavestory" height=128px> Within the Racer object (you can name it whatever you want) there are multiple attributes. In the examples, let's imagine we're creating the character **Quote** from [Cave Story](https://store.steampowered.com/app/200900/Cave_Story/) (pictured left.)

| Attribute | Description | Example |
|---|---|---|
| Racer Prefab | The prefab for the racer (drag and drop to this slot). | [Prefab of your character] | 
| Racer Name | The name shown in-game for this racer. | `Quote` |
| Racer Origin | Where your character originates from. | `Cave Story (2004)` |
| Racer Backstory | A short backstory / blurb of your character -- 500 char limit. | `Quote formed his most recent memories in the dark caves of a floating island. Quote fought bravely against the threats of the island, and emerged as a hero of the native Mimiga alongside Curly Brace and his other newfound friends.` |
| Racer Icon Base | The base (non-colored) image for the character's icon. [(Racer icons?)](https://github.com/EikoBiko/KART-SDK/wiki/Racer-Icons) | <img src="https://github.com/user-attachments/assets/e6c97a75-b6e7-4879-a86d-1c399230ac83" height=64px> |
| Racer Icon Colormap | The map of how to distribute the primary and secondary colors. [(Color map?)](https://github.com/EikoBiko/KART-SDK/wiki/Recolorable-Materials)| <img src="https://github.com/user-attachments/assets/14b957cc-924a-43a7-95c1-ad5a52cf70ec" height=64px> |
| Default Primary Color | The character's default primary color. | ![primary](https://placehold.co/64x32/d74b33/d74b33) |
| Default Secondary Color | The character's default secondary color. | ![secondary](https://placehold.co/64x32/60bd4d/60bd4d) |
| Ad Sheet | A sheet of ads that will be pasted around the track when the race starts. | <img src="https://github.com/user-attachments/assets/079ef465-7784-4924-b92f-eaab33a8b2a9" height=128px>  |