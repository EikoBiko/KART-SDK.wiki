The SDK is packaged with numerous features to make your tracks full of interactive elements.

# Zones
The first set of features worth noting are "Zones", which are things that detect things in the game (notably: racers) and cause things to happen. For instance, a Kill Zone is used to prevent a racer from entering an area by exploding them, and a Bonker is used to bat the racer away. Zones are attached to objects with Trigger Colliders. Once the entity enters the collider, the effect will occur.

##  Bonker / Bonk Zone

<img src="https://github.com/user-attachments/assets/0736ef7f-6ad7-4e74-b97f-32b76137eac0" width=128px height=128px>

Used to bat racers away in a specified direction.
| Parameter  | Description |
| ------------- | ------------- |
| Bonk Power  | The strength at which the bonk will occur.  |
| Direction  | The direction the racer will be batted; this is represented by a green line coming from the object.  |
| Relative To | Which way the direction is interpreted. "World" means no matter what, the racer will be batted in the supplied direction. "Self" means the supplied direction will change depending on the orientation of the object. "Away" means the direction is irrelevant, and will instead bonk racers outward from the center of the object.  | 


## Boost Zone / Boost Changer

<img src="https://github.com/user-attachments/assets/c0312eb9-6140-4ba1-825e-acad5a93e1eb" width=128px height=128px>

Gives racers a speed boost.

| Parameter  | Description |
| ------------- | ------------- |
| Initial Boost Amount  | How much SPEED the racer will acquire the moment the boost activates.  |
| Boost Duration | How long the boost will last if uninterrupted.  |
| On Kart Boost ()| Any events here will trigger the moment the racer acquires the boost.|

## Cling Zone

<img src="https://github.com/user-attachments/assets/1288ad9a-c8ea-47fc-8d14-90504fb6e1cd" width=128px height=128px>

Toggles racers' gravity to dynamically match the direction of the terrain they're driving on.
| Parameter  | Description |
| ------------- | ------------- |
| Release Cling  | If this is enabled, this reverses the effect of cling gravity; their gravity will no longer change with the terrain.  |
| On Exit | If this is enabled, the effect will be applied when the racer exits the zone. |

`Tip: You can add two Cling Zone components to the same trigger collider. If one is set to default options, and the other has both options enabled, the racer will only cling as long as they are within the zone.`

## Cling Zone (With Velocity)

<img src="https://github.com/user-attachments/assets/b6ab02d3-83ff-4660-9de2-46a524e85544" width=128px height=128px>

Toggles racers' gravity to dynamically match the direction of the terrain they're driving on, but only if they are moving fast enough. The effect is lost if the racer dips below the required speed, and their gravity will be forced to a supplied direction.

`Note: When this component is added, a child object will spawn called "Fall Direction". You can position this to determine the direction the racer will fall when their speed is too low.`
| Parameter  | Description |
| ------------- | ------------- |
| Minimum Speed  | The minimum SPEED the racer must be going before falling. |

## Gravity Change Zone / Gravity Changer

<img src="https://github.com/user-attachments/assets/9c679903-0650-4e3c-b9d3-9575432cdd79" width=128px height=128px>

Sets a racer's gravity to a specified direction.

`Note: When this component is added, a child object will spawn called "Fall Direction". You can position this to determine the direction of gravity.`
| Parameter  | Description |
| ------------- | ------------- |
| On Exit | If this is enabled, the effect will be applied when the racer exits the zone. |
| On Kart Gravity Change ()| Any events here will trigger the moment a racer's gravity changes. |

## Heat Zone

<img src="https://github.com/user-attachments/assets/b391b215-e780-4848-bd58-73a9dd0b08a9" width=128px height=128px>

Influences a racer's heat.

| Parameter  | Description |
| ------------- | ------------- |
| Mode | "Per Second" applies the Heat parameter every second. "Ambient" means the racer's resting temperature will be set to the Heat parameter. |
| Heat | How much heat (0 is no heat, 100 is detonation heat) to apply. |

## Kart Detection Zone / Kart Detector

<img src="https://github.com/user-attachments/assets/6c77b379-92e3-4bf9-8a50-884e52b77fe5" width=128px height=128px>

Triggers events when one or more racers are detected.

| Parameter  | Description |
| ------------- | ------------- |
| Only One  | If this is enabled, arrival and leave events will only be fired once one racer enters, and all racers have left.  |
| On Kart Arrive ()| Any events here will trigger when racers arrive.|
| On Kart Stay ()| Any events here will trigger every frame the racers are present.|
| On Kart Arrive ()| Any events here will trigger when racers leave.|

## Kill Zone

<img src="https://github.com/user-attachments/assets/4aa41f07-d000-4620-b23b-e02b74797a70" width=128px height=128px>

Explodes racers.

| Parameter  | Description |
| ------------- | ------------- |
| On Kill ()| Any events here will trigger when racers are detonated.|
| On Exit | If this is enabled, the effect will be applied when the racer exits the zone. |
| Filters | This is a list of various filters -- only racers who fit all of the specifications will explode.|

## Respawn Override Zone

<img src="https://github.com/user-attachments/assets/2ee0f031-020e-41a0-8d84-68cdc1a8d79b" width=128px height=128px>

Manually sets racers' respawn point. This is useful to prevent racers from respawning in the path of a hazard.

| Parameter  | Description |
| ------------- | ------------- |
| Release Respawn Override | If this is enabled, passing through here will release the override instead.|
| Reference Transform | The object listed is the area in which the racer can spawn. The green line represents gravity direction, and the blue line represents forward. |

## Spinout Zone

<img src="https://github.com/user-attachments/assets/a3d0b139-b219-4980-9dcc-f1308b4095e0" width=128px height=128px>

Causes racers to spin out.

| Parameter  | Description |
| ------------- | ------------- |
| Max Spinout Time | The maximum amount of time a racer can spin out from hitting this hazard.|
| On Spin Out ()| Any events here will trigger when racers are spun out.|