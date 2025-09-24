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

## 4. Ray Gun
- Properly Sized and Interactable Ray Gun Model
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

# Sprint 1

## Progress By Epic

## Course Corrections & Reflection
  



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

  
## Team Roles

---

### Maddox Barron  
- **CS Major**
- **Agile Board Director**
- **XR Movement & Interactions**  
- **Physics Development**
- **Playtester**

---

### Landon Prince 
- **CS Major**
- **GitHub Manager**  
- **Model Animation**
- **Playable Environment Development**
- **Playtester**

---

### Nick Bui  
- **CS Major**
- **Networking Lead**
- **Backend Game Logic**  
- **Playtester**

---

### Matthew McCullough 
- **CS Major**
- **Audio/Visual Designer**
- **In-Game UI Design**
- **Playtester**
