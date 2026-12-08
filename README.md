# Survival Island

**Developer:** Gabbie Purchiaroni  
**Course:** CITA417 – Game Engine Architecture  
**Semester:** Fall 2026  
**Game Engine:** Unreal Engine 5.8.4  
**Development Language:** Unreal Engine Blueprints

## 1. Project Overview

Survival Island is a first-person survival game where the player must explore an island, collect resources, craft items, construct shelters, and manage survival statistics while avoiding dangerous wildlife. The game incorporates an inventory system, crafting system, building mechanics, enemy AI, and a dynamic day and night cycle. The core gameplay loop consists of gathering resources, crafting equipment, building structures, and maintaining the player's health and survival needs.

## 2. Controls and Installation

### Controls

| Input | Action |
|---|---|
| W, A, S, D | Movement |
| Mouse | Look Around |
| Left Shift | Sprint |
| Q | Interact |
| E | Open Inventory |
| Left Mouse Button | Use Equipped Item |

### Running the Game

1. Download the packaged Windows build.
2. Extract the ZIP folder.
3. Open the extracted folder.
4. Launch the game's executable (.exe).
5. Select Play from the main menu.

Link to Zip File: https://drive.google.com/file/d/1i9PTsT2Ohlkx-N2-jj8s0Hzjfjjb6Bcp/view?usp=sharing




## 3. Common Lab 08–10 Foundation

The final project builds upon the common foundation established during Labs 08–10.

The following systems were carried over or adapted from previous coursework:

- Lab 08 - Animations
- Lab 09 - Health and Damage
- Lab 10 - Enemy AI

These systems provided a foundation for developing the additional gameplay mechanics required for the final project.

## 4. Individual Extensions

### Extension 1: Inventory and Crafting System

The inventory and crafting system allows players to collect resources, store items, equip tools, and craft new items. Resource validation prevents players from crafting items without the required materials.

### Extension 2: Building System

The building system allows players to construct structures using crafted building materials. A placement preview provides visual feedback before placing an object into the environment.

### Extension 3: Animal AI and Animation

A tiger enemy was incorporated into the island environment. Custom animations and a Blend Space were implemented to transition between different movement animations based on movement speed.

### Extension 4: Dynamic Day and Night Cycle

A dynamic day and night cycle was implemented using Blueprint components to rotate the directional light over time. The speed of the cycle can be adjusted independently of the game's frame rate.

### Extension 5: Procedural Environment Generation

Unreal Engine's Procedural Content Generation (PCG) framework was used to populate the island environment. Density filters were adjusted to balance environmental detail and performance.

### Extension 6: Main Menu and User Interface

A main menu was developed using Unreal Motion Graphics (UMG). Players can start the game, view the controls, or exit the application. A separate menu level prevents gameplay elements from appearing on the title screen.

## 5. Final System Architecture

<img width="508" height="493" alt="Screenshot 2026-12-08 105217" src="https://github.com/user-attachments/assets/922efcfe-1a86-4417-a628-ca4b1443bbf7" />


The project uses a modular Blueprint architecture in which individual gameplay systems communicate through Blueprint functions, components, interfaces, and events. This allows systems to remain organized and reduces the need to place all gameplay functionality inside the player character Blueprint.

## 6. Gameplay Screenshots

<img width="1102" height="550" alt="Screenshot 2026-12-08 101753" src="https://github.com/user-attachments/assets/c32be59c-be6d-4ab7-ac98-594818fc6881" />
<img width="1261" height="776" alt="Screenshot 2026-12-08 101643" src="https://github.com/user-attachments/assets/accda59e-a034-45e4-8597-abc117b10141" />


## 7. Technical Decisions and Trade-Offs

| Technical Decision | Reason | Trade-Off or Limitation |
|---|---|---|
| Blueprint-based development | Allowed rapid development and testing of gameplay systems. | Larger Blueprint graphs can become difficult to maintain. |
| Modular actor components | Separates inventory, building, and player statistics functionality. | Requires communication between multiple components. |
| PCG density filtering | Reduces the number of procedurally generated objects. | Lower density reduces environmental detail. |
| Animation Blend Space | Provides movement animation transitions based on speed. | Requires compatible animations and careful configuration. |
| Separate main menu level | Prevents gameplay systems from interfering with the main menu. | Requires transitioning between levels. |
| Reduced engine scalability | Improves performance on development hardware. | Reduces overall visual quality. |

## 8. Known Issues and Unfinished Features

- The bed currently has an issue with its placement preview and placement functionality, and you can sleep during the day.
- Performance may decrease in areas containing large amounts of procedurally generated objects.
- Scalability and Hardware Requirements for Unreal Engine
- Cannot Unequip Items
- Healing with eating, drinking, and overtime does not work right now

## 9. Third-Party Assets and Resources

| Asset or Resource | Creator/Source | Link |
|---|---|---|
| Tiger Model and Animations | Sketchfab – Blender Artist | (https://sketchfab.com/3d-models/tiger-67bbedd727a047869ef7c7b608445484) |
| Environment Assets | Unreal Engine Fab Assets | https://www.fab.com/ |
| Building Assets | Unreal Engine Fab Assets | https://www.fab.com/ |
| Audio Assets | Game Dev | https://gamedev.tv/courses/unreal-survival/welcome-to-the-course/7200 |
| Tutorials | Game Dev | https://gamedev.tv/courses/unreal-survival/welcome-to-the-course/7200 |

All third-party assets belong to their respective creators and are used in accordance with their applicable licenses.

