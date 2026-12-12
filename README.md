# Cosmix for LeviLauncher Android

## Introduction

Cosmix lets you customize your Minecraft Bedrock character in [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android). Wear a cape made from your own PNG, give your elytra animated wings, or show off your skin in full armor. These changes are visible only on your device.

## Features

- **Cloth capes:** Choose a built-in design, use your skin’s cape, or import a PNG. Adjust the length, thickness, color, and movement.
- **3D wings:** Choose an animated style for your elytra and adjust wing size and motion.
- **Outfit themes:** Mix headwear, face accessories, and back gear with a companion, auras, and trails. Save your favorite combinations as themes.
- **Ghost Armor:** Hide individual armor pieces without unequipping them or losing protection.
- **Swing FX:** Choose Cosmix Classic or another slash style for swords and tools. Add an optional burst on impact.
- **Crit Effects:** Customize the visuals, sounds, and camera movement for critical hits.

## System Requirements

| Requirement | v1.1.2 |
| --- | --- |
| Platform | Android, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android with Preloader and Mod Menu |
| Minecraft Bedrock targets | 1.26.70.3 and 1.26.66.1 |

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases) with Preloader support.
2. Download [`Cosmix-1.1.2.mcmod`](https://github.com/Zxwmwmwm/Cosmix-LL-Android/releases/download/1.1.2/Cosmix-1.1.2.mcmod) from the [release page](https://github.com/Zxwmwmwm/Cosmix-LL-Android/releases/tag/1.1.2) and import it through the launcher’s mod manager.
3. Enable **Cosmix**, then launch one of the Minecraft versions listed above.

## Configuration

Open **Mod Menu → Cosmix** in-game. Use the **Walk**, **Swim**, and **Fly** offsets to position accessories for each pose. In first person, you can toggle auras and trails independently.

### Custom Capes

Save your cape PNG in the following folder or its `capes/` subfolder, then select it in Cosmix:

```text
/storage/emulated/0/Android/media/org.levimc.launcher/Cosmix Custom cape/
```

## Credits & Acknowledgements

- **[Zxwmwmwm](https://github.com/Zxwmwmwm):** Cosmix development.
- **[LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android):** Native mod support and the in-game Mod Menu.

## Contact & Troubleshooting

- **Misplaced accessories:** Check the offset for the affected pose. Set it to zero to restore the default position.
- **Duplicate effects:** Disable the standalone Swing Effects or Crit Effects mod if you use the same effect in Cosmix.

When [reporting a bug](https://github.com/Zxwmwmwm/Cosmix-LL-Android/issues), include your Cosmix, Minecraft, and LeviLauncher versions, the affected cosmetic, and steps to reproduce the issue.
