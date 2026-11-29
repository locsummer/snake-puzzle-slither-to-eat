# 🐍 Snake Puzzle: Slither to Eat! (Landscape Edition)

[![Download APK](https://img.shields.io/badge/Download-APK%20(Direct)-brightgreen?style=for-the-badge&logo=android)](https://github.com/locsummer/snake-puzzle-slither-to-eat/raw/main/snake-puzzle.apk)
[![Platform - Android](https://img.shields.io/badge/Platform-Android%20Kotlin-blue?style=for-the-badge&logo=kotlin)](android/)
[![Platform - iOS](https://img.shields.io/badge/Platform-iOS%20Swift-orange?style=for-the-badge&logo=swift)](ios/)
[![Levels - 50 Verified](https://img.shields.io/badge/Levels-50%20(BFS%20Verified)-purple?style=for-the-badge)](levels/)

> 📥 **Direct APK Download:** [**Click here to download `snake-puzzle.apk`**](https://github.com/locsummer/snake-puzzle-slither-to-eat/raw/main/snake-puzzle.apk)

---

A complete, upgraded, and highly optimized native remake of the classic puzzle game **Snake Puzzle: Slither to Eat** (inspired by the rigid-body gravity physics of *Apple Worm / Snakebird*), built natively in parallel for both mobile platforms:

- 🍏 **iOS:** Built 100% with **Swift** & **SwiftUI** (locked to **Landscape** orientation, iOS 15.0+).
- 🤖 **Android:** Built 100% with **Kotlin** & **Jetpack Compose** (locked to **Landscape** orientation, Android 7.0 / SDK 24+).
- 📦 **Pre-built Android APK:** Ready-to-install `snake-puzzle.apk` included right in the root of this repository!

---

## 🌟 Key Highlights in Master Edition

### 1. 📱 Landscape-First Design
- Locked to `sensorLandscape` on Android and `UIInterfaceOrientationLandscape` on iOS.
- Ergonomic Landscape HUD layout:
  - **Thumb D-Pad:** Positioned on the left by default, or switchable to the right side in Settings for left/right-handed play.
  - **Centered Puzzle Board:** Automatic aspect-ratio scaling (`Aspect Ratio Auto-fit`) with notch / Dynamic Island safe-area support.
  - **Right-Side Action Controls:** Unlimited Undo, instant Reset, Skins selector, Levels map, Scoreboard, and Settings (audio & control preferences).
  - **Top Status Bar:** Displays the current World, Level, remaining Apples, Hearts, Timer, Score, and live status banners.

### 2. 🐍 Expressive 2.5D Animated Snake Character
- 2.5D stylized cartoon snake with depth shading, drop shadows, and glossy scales.
- Large expressive eyes with dynamic pupils that automatically look toward the next movement direction.
- Playful flicking tongue, cute blushing cheeks, and an excited open mouth when approaching an apple.
- Smoothly curving body segments that taper cleanly toward the tail.

### 3. 🎭 5 Unique Snake Skins
1. 🟢 **Apple Worm (Classic / Emerald):** Classic vibrant green scales with bright highlights and a lime-yellow belly.
2. 🟡 **Golden Dragon:** Royal gold scales, gleaming amber dragon eyes, and mini dragon horns.
3. 🟣 **Cyber Neon:** Futuristic glowing cyan and magenta body with neon accents.
4. 🍓 **Strawberry Candy:** Sweet pastel pink finish with cute strawberry seed spots.
5. 🌑 **Shadow Phantom:** Mysterious dark violet body outlined with a magical purple aura.

### 4. 🌍 50 Complete Levels Across 5 Worlds (100% Solvable)
All 50 levels have been analyzed, simulated, and **100% verified solvable using BFS (Breadth-First Search)**:
- 🌿 **World 1: Green Meadows (Levels 1–10):** Learn core slithering, eating apples, bridging gaps, and reaching the portal.
- 💎 **World 2: Crystal Caverns (Levels 11–20):** Sparkling crystal caves, tight rock mazes, and spike hazards.
- 🏛️ **World 3: Sunken Ruins (Levels 21–30):** Mossy flooded ancient ruins, multi-tier step puzzles, and gravity challenges.
- ☁️ **World 4: Sky Citadel (Levels 31–40):** Floating sky fortresses above bottomless chasms requiring precise drop planning.
- 🌋 **World 5: Magma Core (Levels 41–50):** Fiery lava depths, dense spike traps, and master-level brain teasers.

### 5. 🔊 Procedural Chiptune Audio Synthesizer
- **Chiptune Background Music (BGM):** Automatically loops a gentle retro 8-bit adventure melody synthesized procedurally with zero external audio asset overhead.
- **Sound Effects (SFX):**
  - Slither whoosh
  - Crisp apple crunch
  - Dimensional portal activation chime
  - Gravity drop whoosh
  - Spike collision hit
  - Cheerful victory arpeggio fanfare
- Independently toggle BGM, SFX, and Haptic Feedback in Settings.

### 6. 🛠️ Core Gameplay Polish & Bug Fixes
- ✅ **Responsive Movement:** Separated virtual D-Pad input and swipe gesture pipelines with optimized hit targets to eliminate dropped inputs and movement freezes.
- ✅ **Accurate Apple Consumption:** Synchronized grid coordinates between the snake's head and apples, triggering instant munch SFX, body growth, and particle effects.
- ✅ **Portal Mechanics:**
  - While apples remain, the portal stays locked (showing a padlock icon and a purple vortex ring). Entering it early displays: `🔒 Portal locked! Collect all apples first!`.
  - Eating the final apple lights up and unlocks the spinning vortex with an activation chime. Slither into the portal center to clear the level.
- ✅ **Rigid-Body Gravity Physics:** Accurately evaluates ground support across every body segment, dropping smoothly when unsupported.

---

## 🎮 Controls & Shortcuts

| Control | Description |
|---|---|
| **Virtual D-Pad** | Tap the on-screen Up, Down, Left, and Right arrows |
| **Swipe Gestures** | Swipe quickly in the direction you want the snake to slither |
| **Undo (↩️)** | Step back one move (unlimited undo history) |
| **Reset (🔄)** | Instantly restart the current level |
| **Skins (🎭)** | Open the wardrobe to switch snake skins |
| **Levels (🗺️)** | Browse all 50 levels and track earned stars |
| **Scoreboard (🏆)** | View local Top 10 high scores |
| **Settings (⚙️)** | Toggle BGM, SFX, Haptics, and D-Pad side (Left / Right) |

---

## 📁 Project Structure

```
snake-puzzle-slither-to-eat/
├── snake-puzzle.apk             # 📦 Pre-built Android debug APK (~15.6MB)
├── levels/
│   └── levels.json              # 50 levels across 5 worlds (100% BFS verified)
├── ios/                         # 🍏 Native iOS project (Swift + SwiftUI)
│   ├── Package.swift            # SPM Package Manifest
│   ├── SnakePuzzle.xcodeproj    # Standard Xcode project
│   └── SnakePuzzle/
│       ├── App/                 # SnakePuzzleApp.swift, Info.plist (Landscape locked)
│       ├── Models/              # SnakeSkin, Position, Direction, CellType, GameState, Level
│       ├── Engine/              # SnakePuzzleEngine, LevelRepository
│       ├── Audio/               # SoundManager (CoreAudio / Tone & BGM Synthesizer)
│       ├── Views/               # LandscapeGameHUD, GameBoardRenderer, Modals, Settings...
│       └── Resources/           # levels.json
└── android/                     # 🤖 Native Android project (Kotlin + Jetpack Compose)
    ├── build.gradle.kts
    ├── settings.gradle.kts
    ├── gradlew / gradlew.bat
    └── app/
        ├── build.gradle.kts
        └── src/main/
            ├── AndroidManifest.xml   # sensorLandscape lock & Safe Area
            ├── assets/levels.json    # Synced 50-level dataset
            ├── java/com/snakepuzzle/game/
            │   ├── MainActivity.kt   # Immersive Landscape Fullscreen
            │   ├── model/            # SnakeSkin, Position, Direction, CellType, GameState, Level
            │   ├── engine/           # SnakePuzzleEngine, LevelRepository
            │   ├── audio/            # SoundManager (AudioTrack PCM BGM & SFX Synthesizer)
            │   └── ui/               # LandscapeGameHUD, GameCanvas 2.5D, Modals, Theme
            └── res/values/           # strings.xml, colors.xml, themes.xml
```

---

## 🚀 Installation & Building

### 1. Direct Android APK Installation
The pre-compiled APK is located at:
```
snake-puzzle.apk
```
Transfer `snake-puzzle.apk` to your Android device (via USB, Google Drive, or messaging app) and tap **Install** to play right away.

### 2. Rebuild Android from Source (Gradle)
```bash
cd android
./gradlew assembleDebug
```
The newly built APK will be generated at: `android/app/build/outputs/apk/debug/app-debug.apk`.

### 3. Run the iOS Project on macOS (Xcode)
1. Open the Xcode project:
   ```bash
   open ios/SnakePuzzle.xcodeproj
   ```
2. Select a Simulator (e.g. iPhone 15 Pro Max) or connect a physical iPhone.
3. Press **Cmd + R** to build and run the game in automatic Landscape mode.
