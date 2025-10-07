# Sole Survivor
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/d03bbac1-182d-4bbc-8e3e-e57baf2da70c" />

# Overarching Epics
## 1. Player Movement
- Add in VR Interactions and Walking
- Add in Sprinting Mechanics
- Adjust Physics to Support Low Gravity Jumps

## 2. Scene Development
- Playable Map of Mars
- Proper Constraints to Prevent Escaping the Map
- Adjust Physics to Alter Gravity Strength
- Limit Mesh Colliders to Improve Performance

## 3. Martian Enemies
- Animated Martian Enemy Model
- AI Implemented to Chase Nearest Player
- Attacks Animated and Deal Damage to Player
- Enemy Health Affected by Ray Gun

## 4. Gun
- Properly Sized and Interactable Gun Model
- SFX and Shooting Mechanics Implemented
- Projectiles Deal Damage to Enemies
- Shooting Controls Mapped to Controller

## 5. Defensive Tasks
- Multiple Tasks Created and Placed Around Map
- Random Task Generation
- Tasks Effect Enemy Spawn Rate

## 6. Networking
- Join Page Created
- Players Can Join a Server

# Sprint 2

## What Was Added?

## Progress By Epic
## 1. Player Movement
- ✚ Sprint Mechanic (Left Thumbstick)
- ✚ Jetpack Mechanic (Right Thumbstick)

## 2. Scene Development


## 3. Martian Enemies
- ✚ Navmesh improved to cover scene
- ✚ Navagent Model tweaked to allow AI agents to climb sloped surfaces
- ✚ Navagent parameters tweaked to prevent agent spin, and keep line of focus directed on player
- ✚ Martian enemy attack animation added when in proximity of player
- ✚ Martian enemy death animation added, occurs when a configurable collision force is detected on the enemy

## 4. Gun
- ✚ Gun prefab added with animations and sound
- ✚ Shooting script added that generates and sends a bullet in the direction of the gun
- ✚ Bullets can trigger enemy death animation

## 5. Defensive Tasks
...

## 6. Networking
...

## Progress Video

# Sprint 1

## What Was Added?

This sprint was designed to get a few basic requirements underway so that we could begin refining, testing, and developing as soon as possible. 
1. **Movement**: An intitial player object was created that includes the `PlayerController`, and `FirstPersonController` scripts. This allows us to move the player in Unity via arrows/WASD for testing, and additionally move in VR either physically or through the use of the left thumbstick. Additionally, the Camera Rig and Interactions building blocks were added to set up the first-person camera perspective and object grabbing. One issue we ran into was that when you first add the Camera Rig and then add the Interactions building block, both components include prefabs for the controllers. This led to very glitchy movement, so to fix this we removed the controller prefabs from the Camera Rig and rely solely on those in the Interactions block.
2. **Interactions**: As mentioned above, we added the interactions rig which allows us to use our controllers to pick up grabbable objects and throw them around with physics enabled. One issue we ran into was that a grabable object, when touched to the player, would enact a force upon the player and throw them backwards. To fix, we implemented three seperate collision layers: scene, player, and grabbable, and enforced that grabables and player layers could not interact. Additionally, we added in a raygun prefab and altered its properties so that it too could become interactable.
3. **Environment**: We set up an initial map of Mars using the `PolyAngel_SpacePack` that will act as our main playing ground. We added in colliders to all necessary elements and experimented with some other SFX like dust particles. One thing we discovered through research is that mesh colliders tend to be more resource intensive, so where applicable we will prioritize box/capsule colliders if it does not have a major effect on player experience.
4. **Enemies & AI**: Additionally, we located an alien prefab that will act as our enemies for the game. We were able to get a basic walking animation complete. Additionally, we added in a basic script to follow the player. There are some issues with the enemy movement in regards to angled surfaces that will need to be worked out, but for now we have a basic starting place. We have these updates, while in development, in a seperate scene from `Mars_Main`.

## Progress By Epic
## 1. Player Movement
- ✚ XR Camera Rig Added
- ✚ XR Interactions Rig Added
- ✚ Player Movement in VR via Controller

## 2. Scene Development
- ✚ Initial Map Created
- ✚ SFX In Testing

## 3. Martian Enemies
- ✚ Alien Prefab Added to Project
- ✚ Walking Animation Added
- ✚ Basic Tracking AI Added

## 4. Ray Gun
- ✚ Ray Gun Prefab Added
- ✚ Prefab Made Interactable

## 5. Defensive Tasks
...

## 6. Networking
...

## Progress Video
https://www.loom.com/share/34699570500e498397ed2b023c2b2cdc?sid=a3b1d842-2174-484f-86b7-410f54adb888



# 📒 Project Notes and Findings (Updated As Discovered)

## 🎯 Colliders
- Adding a **Mesh Collider** to a prefab won’t directly work if the prefab has sub-components.  
- Either use a **Box Collider** or add a mesh collider to each sub-component individually.

## 🏗️ Building
- When building with multiple scenes:  
  - Go to **File → Build Settings → Scenes**.  
  - Move the scene you want to load **to the top of the list**.

## 🎮 Grabbable Items
1. On Mesh:  
   - Turn **off** `isTrigger` (prevents falling through floor)  
   - Turn **on** Gravity  
   - Turn **off** Kinematics  
   - Change **Collision Detection** from *Discrete* → *Continuous*  

2. To prevent objects from “pushing back” and sending the player flying:  
   - Create **3 layers**: Player, Scene, Grabbable  
   - Go to **Project Settings → Physics → Collision Matrix**  
   - Uncheck the interaction between **Grabbables ↔ Player**

  
# Team Roles

---

## Maddox Barron  
- **CS Major**
- **Agile Board Director**
- **XR Movement & Interactions**  
- **Physics Development**
- **Playtester**

---

## Landon Prince 
- **CS Major**
- **GitHub Manager**  
- **Model Animation**
- **Playable Environment Development**
- **Playtester**

---

## Nick Bui  
- **CS Major**
- **Networking Lead**
- **Backend Game Logic**  
- **Playtester**

---

## Matthew McCullough 
- **CS Major**
- **Audio/Visual Designer**
- **In-Game UI Design**
- **Playtester**
