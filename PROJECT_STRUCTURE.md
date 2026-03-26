# Aradhya-Studio Project Folder Structure Guide

## 📁 Complete Directory Organization

```
Aradhya-Studio/
│
├── 📄 README.md                          # Main project overview
├── 📄 LICENSE                            # MIT License
├── 📄 .gitignore                         # Git ignore file
├── 📄 CHANGELOG.md                       # Version history
│
├── 📂 Assets/                            # All game assets
│   ├── 📂 Scripts/                       # C# scripts
│   │   ├── 📂 Characters/
│   │   │   ├── PlayerController.cs
│   │   │   ├── AryandController.cs
│   │   │   ├── MeeraController.cs
│   │   │   ├── CharacterAbilities.cs
│   │   │   └── DualCharacterSystem.cs
│   │   │
│   │   ├── 📂 Puzzles/
│   │   │   ├── PuzzleManager.cs
│   │   │   ├── LogicPuzzle.cs
│   │   │   ├── IntuitionPuzzle.cs
│   │   │   ├── DualPuzzle.cs
│   │   │   └── PuzzleSequence.cs
│   │   │
│   │   ├── 📂 UI/
│   │   │   ├── MainMenuController.cs
│   │   │   ├── HUDManager.cs
│   │   │   ├── PauseMenuController.cs
│   │   │   ├── InventoryUI.cs
│   │   │   └── DialogueSystem.cs
│   │   │
│   │   ├── 📂 Managers/
│   │   │   ├── GameManager.cs
│   │   │   ├── SaveManager.cs
│   │   │   ├── LevelManager.cs
│   │   │   ├── AudioManager.cs
│   │   │   └── EventManager.cs
│   │   │
│   │   ├── 📂 Environment/
│   │   │   ├── InteractableObject.cs
│   │   │   ├── Mechanic.cs
│   │   │   ├── EnvironmentDamage.cs
│   │   │   └── AreaTrigger.cs
│   │   │
│   │   ├── 📂 Camera/
│   │   │   └── CameraController.cs
│   │   │
│   │   └── 📂 Utilities/
│   │       ├── Logger.cs
│   │       ├── Constants.cs
│   │       ├── Helpers.cs
│   │       └── Extensions.cs
│   │
│   ├── 📂 Scenes/                       # Unity scenes
│   │   ├── 📂 Satyug/                  # Age of Truth (500 missions)
│   │   │   ├── Satyug_Hub.unity
│   │   │   ├── Agni-Smriti.unity       # First mission
│   │   │   ├── Temple_01.unity
│   │   │   ├── Temple_02.unity
│   │   │   └── Boss_Arena.unity
│   │   │
│   │   ├── 📂 Tretayug/                # Age of Virtue (500 missions)
│   │   │   ├── Tretayug_Hub.unity
│   │   │   ├── Kingdom_01.unity
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Dwaparyug/               # Age of Duality (500 missions)
│   │   │   ├── Dwaparyug_Hub.unity
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Kaliyug/                 # Age of Darkness (Future)
│   │   │   └── Kaliyug_Hub.unity
│   │   │
│   │   ├── 📂 Menus/
│   │   │   ├── MainMenu.unity
│   │   │   ├── Settings.unity
│   │   │   ├── Credits.unity
│   │   │   └── LoadingScreen.unity
│   │   │
│   │   └── MainHub.unity                # Central navigation scene
│   │
│   ├── 📂 Prefabs/                      # Reusable game objects
│   │   ├── 📂 Characters/
│   │   │   ├── Aryan.prefab
│   │   │   └── Meera.prefab
│   │   │
│   │   ├── 📂 Enemies/
│   │   │   ├── DarkEntity.prefab
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Puzzles/
│   │   │   ├── FirePuzzle.prefab
│   │   │   ├── WindPuzzle.prefab
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Items/
│   │   │   ├── Artifact.prefab
│   │   │   ├── Potion.prefab
│   │   │   └── ...
│   │   │
│   │   ├── 📂 UI/
│   │   │   ├── HUD.prefab
│   │   │   ├── DialogueBox.prefab
│   │   │   └── ...
│   │   │
│   │   └── 📂 Environment/
│   │       ├── Torch.prefab
│   │       ├── Door.prefab
│   │       └── ...
│   │
│   ├── 📂 Models/                      # 3D models (.fbx, .obj)
│   │   ├── 📂 Characters/
│   │   │   ├── Aryan.fbx
│   │   │   ├── Meera.fbx
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Environments/
│   │   │   ├── Temple_Structure.fbx
│   │   │   ├── Pillar.fbx
│   │   │   └── ...
│   │   │
│   │   ├── 📂 Props/
│   │   │   ├── Torch.fbx
│   │   │   ├── Statue.fbx
│   │   │   └── ...
│   │   │
│   │   └── 📂 Enemies/
│   │       └── ...
│   │
│   ├── 📂 Textures/                    # Texture maps
│   │   ├── 📂 PBR/
│   │   │   ├── Stone_Albedo.png
│   │   │   ├── Stone_Normal.png
│   │   │   ├── Stone_Metallic.png
│   │   │   └── Stone_Roughness.png
│   │   │
│   │   ├── 📂 Characters/
│   │   │   ├── Aryan_Skin.png
│   │   │   ├── Meera_Cloth.png
│   │   │   └── ...
│   │   │
│   │   └── 📂 UI/
│   │       ├── Button_Icon.png
│   │       ├── Background.png
│   │       └── ...
│   │
│   ├── 📂 Materials/                   # Unity materials
│   │   ├── Stone.mat
│   │   ├── Fire.mat
│   │   ├── Water.mat
│   │   └── ...
│   │
│   ├── 📂 Audio/                       # Sound files
│   │   ├── 📂 Music/
│   │   │   ├── Satyug_Theme.wav
│   │   │   ├── Agni-Smriti_Battle.wav
│   │   │   ├── Menu_Background.wav
│   │   │   └── ...
│   │   │
│   │   ├── 📂 SFX/
│   │   │   ├── 📂 UI/
│   │   │   │   ├── ButtonClick.wav
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── 📂 Footsteps/
│   │   │   │   ├── Stone_Walk.wav
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── 📂 Effects/
│   │   │   │   ├── Fire_Ignite.wav
│   │   │   │   ├── Puzzle_Solved.wav
│   │   │   │   └── ...
│   │   │   │
│   │   │   └── 📂 Voices/
│   │   │       ├── Aryan_Voice.wav
│   │   │       ├── Meera_Voice.wav
│   │   │       └── ...
│   │   │
│   │   └── 📂 Ambient/
│   │       ├── Temple_Ambience.wav
│   │       ├── Wind.wav
│   │       └── ...
│   │
│   ├── 📂 Animations/                  # Animation files
│   │   ├── 📂 Characters/
│   │   │   ├── Aryan_Idle.anim
│   │   │   ├── Aryan_Walk.anim
│   │   │   ├── Aryan_Analysis.anim
│   │   │   ├── Meera_Idle.anim
│   │   │   ├── Meera_Walk.anim
│   │   │   ├── Meera_Meditate.anim
│   │   │   └── ...
│   │   │
│   │   └── 📂 Environmental/
│   │       ├── Door_Open.anim
│   │       ├── Fire_Activate.anim
│   │       └── ...
│   │
│   ├── 📂 UI/                          # UI prefabs & screens
│   │   ├── Buttons.prefab
│   │   ├── Panels.prefab
│   │   ├── HUD_Layout.prefab
│   │   └── ...
│   │
│   ├── 📂 Particles/                   # VFX & particle effects
│   │   ├── Fire_Burst.prefab
│   │   ├── Wind_Spiral.prefab
│   │   ├── Magic_Aura.prefab
│   │   └── ...
│   │
│   └── Resources/                       # Dynamic loading resources
│       ├── Configs/
│       │   ├── GameConfig.json
│       │   └── LevelConfig.json
│       └── Localization/
│           ├── English.json
│           ├── Hindi.json
│           └── Marathi.json
│
├── 📂 ProjectSettings/                  # Unity project settings
│   ├── ProjectSettings.asset
│   ├── EditorBuildSettings.asset
│   └── ...
│
├── 📂 Packages/                         # Package dependencies
│   ├── manifest.json
│   └── packages-lock.json
│
├── 📂 Docs/                            # Documentation
│   ├── 📄 README.md                    # This file
│   ├── 📄 Game_Design_Document.md      # Complete GDD
│   ├── 📄 Technical_Architecture.md    # System design
│   ├── 📄 Story_Bible.md               # Narrative & world
│   ├── 📄 Character_Design.md          # Character profiles
│   ├── 📄 Puzzle_Catalog.md            # All puzzle designs
│   ├── 📄 Art_Style_Guide.md           # Visual direction
│   ├── 📄 Audio_Design_Doc.md          # Sound design specs
│   └── 📄 DEVELOPMENT_GUIDE.md         # How to contribute
│
└── 📂 Tools/                           # Development tools
    ├── 📂 Scripts/                     # Build/automation scripts
    │   └── BuildScript.sh
    └── 📂 Configs/                     # Tool configurations
        └── EditorConfig.xml
```

---

## 🎯 Key Principles

### Asset Organization
- ✅ **Group by function**, not by Yuga initially
- ✅ **Prefix naming**: Character_, Enemy_, Puzzle_
- ✅ **Version control**: Keep scenes/scripts, not huge binary files
- ✅ **Use Git LFS** for audio/video/large textures

### Naming Conventions
- **Scenes**: `YugaName_MissionName.unity` (e.g., `Satyug_AgniSmriti.unity`)
- **Scripts**: PascalCase (e.g., `PuzzleManager.cs`)
- **Prefabs**: `ObjectType_Name.prefab` (e.g., `Character_Aryan.prefab`)
- **Textures**: `TextureName_Type.png` (e.g., `Stone_Albedo.png`)

### Documentation
- Keep Docs/ updated with every major change
- Create branch-specific docs for experimental features
- Link to external references (Blender files, design PDFs)

---

## 🚀 Initial Setup Checklist

```
□ Create main folder: Aradhya-Studio/
□ Initialize Git: git init
□ Create .gitignore file
□ Create Assets/ folder structure
□ Create Docs/ with templates
□ Add README.md & LICENSE
□ First commit: "Initial project setup"
□ Set up GitHub repository
□ Push to remote origin
□ Create GitHub Issues for Phase 1 tasks
□ Invite team members
```

---

## 💡 Pro Tips for Growth

1. **Start simple**: Build only what's needed for first mission
2. **Reusable systems**: Design prefabs & scripts for easy scaling
3. **Documentation**: Document as you build, not after
4. **Collaboration**: Use GitHub Issues for task tracking
5. **Backup regularly**: Cloud sync + local backups

---

**"From organization comes clarity; from clarity comes creation." — Aradhya Studios**

*Keep building, Bunny! 🚀*
