# My 2D Project

[cite_start]This is a 2D platformer game developed in C# using the Unity game engine. 

[cite_start]Based on the project files, the game features a player who navigates levels by jumping on various platforms, collecting items, and managing health[cite: 2, 16, 17, 18]. [cite_start]The project is built using Unity version `6000.0.49f1` [cite: 1] [cite_start]and C# 9.0 [cite: 1][cite_start], targeting a 64-bit Windows build.

## 🎮 Features (Inferred from Scripts)

* [cite_start]**Player Mechanics:** Core player movement (`PlayerControl.cs`) [cite: 2] [cite_start]and a health system (`PlayerHealth.cs`)[cite: 17].
* [cite_start]**Dynamic Platforms:** Includes moving platforms (`Mover.cs`) [cite: 18][cite_start], rotating platforms (`Rotator.cs`) [cite: 16][cite_start], and "sticky" platforms (`StickPlatform.cs`)[cite: 17].
* [cite_start]**Collectibles:** A system for players to collect items (`Collector.cs`)[cite: 2].
* [cite_start]**Game Management:** A central `GameManager.cs` [cite: 20] [cite_start]for handling game states and a `LevelDIsplay.cs` [cite: 15] for UI.
* [cite_start]**Level Progression:** A script to handle reaching the end of a level (`FinishLevel.cs`)[cite: 21].
* [cite_start]**Smooth Camera:** A `CameraFollow.cs` script [cite: 20] that tracks the player through the level.

---

## 🔧 Technical Stack

* [cite_start]**Game Engine:** Unity `6000.0.49f1` 
* [cite_start]**Language:** C# 9.0 
* [cite_start]**Target Framework:** .NET Standard 2.1 
* [cite_start]**Platform Target:** StandaloneWindows64 
* **Key Unity Packages:**
    * [cite_start]TextMesh Pro [cite: 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21]
    * [cite_start]Unity Input System [cite: 95]
    * [cite_start]2D Animation [cite: 89]
    * [cite_start]2D SpriteShape [cite: 83]
    * [cite_start]2D IK [cite: 83]
    * [cite_start]2D Tilemap Extras [cite: 91]

---

## 📂 Core Scripts

This project is built around the following custom scripts found in the `Assets/Scripts/` directory:

* [cite_start]`GameManager.cs` [cite: 20]
* [cite_start]`CameraFollow.cs` [cite: 20]
* [cite_start]`FinishLevel.cs` [cite: 21]
* [cite_start]`LevelDIsplay.cs` [cite: 15]
* [cite_start]`Collector.cs` [cite: 2]
* [cite_start]`Player/PlayerControl.cs` [cite: 2]
* [cite_start]`Player/PlayerHealth.cs` [cite: 17]
* [cite_start]`Platform/Mover.cs` [cite: 18]
* [cite_start]`Platform/Rotator.cs` [cite: 16]
* [cite_start]`Platform/StickPlatform.cs` [cite: 17]

---

## 🚀 How to Run

1.  Clone this repository.
2.  Open the project folder using **Unity Hub**.
3.  Ensure you have **Unity version `6000.0.49f1`** or newer installed.
4.  Once the project is open, navigate to the `Assets/Scenes/` folder (or your main scene location).
5.  Load your main game scene.
6.  Press the **Play** button in the Unity Editor.

---
*This README was generated based on the project's `.csproj` and `.sln` files.*
