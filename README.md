# 🎥 Orbital Camera

*A smooth orbital camera system written in C# on top of Aiv.Fast3D.*

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat&logo=dotnet&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-Aiv.Fast3D-5586A4?style=flat&logo=opengl&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

![Orbital camera in action](https://github.com/user-attachments/assets/471a9e50-0695-400d-a49e-4da08fcc87c7)

## 🔎 overview/

This is a small 3D scene where you steer an Ivysaur across a grass field with **WASD**, look around with the **mouse** and zoom with the **mouse wheel**. The Pokémon is there for show. The project is about the camera: a third-person orbital rig that stays locked onto the character while the player rotates and zooms freely around it.

- **Why:** I built it as the first-year final exam for the *Video Game Programming* course at **Accademia Italiana Videogiochi (AIV)**, on top of Aiv.Fast3D, the school's lightweight C# wrapper around OpenGL/OpenTK.
- **Engineering focus:** There is no engine and no editor. I wrote the camera math, the character-facing logic and the rendering setup by hand.
- **What I learned:**
  - Applying trigonometry directly to a real gameplay problem (orbiting a camera with polar coordinates).
  - Programming 3D movement, rotation and camera control from scratch, without an engine underneath.
- **Status:** Complete.

## 🕹️ functional/

### Quick start

**Dependencies:** Aiv.Fast2D 1.0.3, Aiv.Fast3D 1.0.1, AssimpNet 4.1.0 and OpenTK 3.2, all restored via NuGet (`packages.config`).

**Setup**

1. Clone the repo and open `OrbitalCamera/OrbitalCamera.sln` in Visual Studio.
2. Restore the NuGet packages (Aiv.Fast2D, Aiv.Fast3D, AssimpNet, OpenTK).
3. Build and run. The result is a self-contained Windows executable, with no external assets to configure.

No playable build is currently available, only the source.

### Usage

| Input | Action |
|---|---|
| `W / A / S / D` | Move Ivysaur, relative to camera orientation |
| `Mouse movement` | Orbit the camera around the character |
| `Mouse wheel` | Zoom in/out |

### Configuration

Camera distance, min/max zoom, mouse sensitivity, movement and rotation speed, and character turn-smoothing are all tunable constants in `Player.cs`.

### Tech stack

C#, [Aiv.Fast3D](https://github.com/) / Aiv.Fast2D (AIV's teaching wrapper around OpenTK/OpenGL), AssimpNet (model import) and OpenTK 3.2, targeting .NET Framework 4.8.

## ⚙️ technical/

### Architecture

Three classes, with no framework abstractions in between:

- `Program` handles the window and game loop, ground plane generation and lighting setup.
- `Player` owns the `PerspectiveCamera`, reads input, and drives the orbit math and movement.
- `Ivysaur` wraps the imported mesh (loaded via `SceneImporter`/AssimpNet) and handles positioning, scaling and the smooth turn-to-face rotation.

### Key algorithms & data structures

**Orbit math:** The camera isn't parented to the character. Its position is recomputed every frame in polar coordinates around the Ivysaur:

```csharp
camera.Position3 = new Vector3(
    Mathf.Cos(accumulator) * distance * scrollMultiplied,
    offset.Y,
    Mathf.Sin(accumulator) * distance * scrollMultiplied
) + Ivysaur.GetPosition();
```

`accumulator` is an angle driven by the raw mouse delta on X, and `distance * scrollMultiplied` is the radius, with the scroll clamped between a minimum and a maximum. The result is re-centered on the character's current position each frame. The WASD movement direction comes from the camera's own forward and right vectors, so moving and strafing always feel camera-relative.

**Lighting and rendering:** The ground plane uses a single directional light with diffuse and specular maps, tiled via scaled UVs. The Ivysaur model uses six directional lights, one facing each axis, to approximate ambient fill without a true ambient/IBL setup. It also has a diffuse map and a glossiness map fed into `DrawPhong`.

### Design decisions

**Euler rotation wrap-around**

- **Problem:** Rotations use Euler angles, which is what Aiv.Fast3D's `EulerRotation3` API gives you by default, and not quaternions. When the Ivysaur turned to face the camera direction, its Y-rotation visibly snapped back every time it crossed the ±180° boundary.
- **Choice:** I wrote explicit angle-wrapping helpers. `NormalizeAngle` keeps the camera and character heading in the -180°/180° range, and a custom `LerpAngle` computes the shortest signed delta between current and target rotation before interpolating. The turn-to-face logic in `Ivysaur.SetForwardPokemon` now always takes the short way around, without popping.

### Known limitations

- The whole rotation system is based on Euler angles because the wrapper's API requires it. That works here, with a single Y-axis rotation and no roll or pitch on the character, but it wouldn't scale cleanly to free 3D rotation on multiple axes. In that case quaternions would be worth their complexity.
- Camera offset, zoom range and speeds are hardcoded constants and can't be configured at runtime.

## License & credits

Released under the [MIT License](LICENSE).
