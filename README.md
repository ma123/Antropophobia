# Antropophobia

A virtual-reality prototype for Samsung Gear VR, made in Unity. Anthropophobia is the fear of people. The app puts you in a 3D school building, a corridor and a classroom, with people sitting around you and the murmur of a crowd. The idea was to let someone face a room full of people step by step, from the safety of a headset.

## What is in the scene

- A school interior built from a modular level kit: corridors, a lift, and a classroom with desks and chairs.
- Eleven characters seated on chairs (prefabs in `Assets/AntroPrefab/`), with idle animations.
- Ambient crowd murmur placed in the scene (`dav*.mp3`), plus laughter clips (`smiech*.mp3`) in `Assets/Sounds/`.
- Head tracking from the Gear VR headset to look around the room; the back button quits.

There is no gameplay or scoring. It is an environment to be in.

## Project

| | |
| --- | --- |
| Engine | Unity 5.4.1f1 |
| Platform | Android, Samsung Gear VR (Oculus Mobile) |
| Package | `sk.ag.antropophobia` |
| Main scene | `Assets/Scenes/MainScene.unity` |

Most of `Assets/` is third-party content:

| Folder | What it is |
| --- | --- |
| `_makeYOURlevel_LITE/` | Modular building kit with uScript logic (lift doors, animations) |
| `furniture/` | Classroom furniture |
| `Models/` | Character models |
| `MoveMotionPack/` | Character animations |
| `AntroPrefab/` | This project's seated characters, built from the models above |
| `Scripts/QuitApplication.cs` | The only custom script: quit on the back button |

## Opening the project

1. Install **Unity 5.4** (5.4.1f1) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive).
2. Open the repository folder in Unity Hub and open `Assets/Scenes/MainScene.unity`.
3. Press Play to walk through the scene in the editor.

### Running it on a Gear VR

Gear VR apps only start on a phone whose Oculus signature file is in the project.

1. Generate a signature file for your phone with the Oculus OSIG generator.
2. Put it in `Assets/Plugins/Android/assets/`, replacing the one that is there.
3. In **Player Settings**, keep **Virtual Reality Supported** on with the Oculus SDK, then build and run on the phone.

Samsung Gear VR and its Oculus Mobile runtime are discontinued, so running it today needs a compatible Samsung phone with the Oculus app still installed. The scene can be ported to a current headset by replacing the VR setup.

`Untitled.apk` in the repository root is an old build of the app.
