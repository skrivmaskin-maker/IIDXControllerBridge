# IIDX Controller Bridge (experimental source project)

This Android Studio project is a proof-of-concept accessibility touch bridge for the reported WiseGroup SmartJoy Dual PLUS adapter inputs.

## Reported mapping

| Physical control | Android keycode |
|---|---:|
| Key 1 | 191 |
| Key 2 | 194 |
| Key 3 | 190 |
| Key 4 | 195 |
| Key 5 | 189 |
| Key 6 | 192 |
| Key 7 | 203 |
| Scratch clockwise | 200 |
| Scratch counterclockwise | 202 |
| Start | 196 |
| Select | 197 |

## Build

Open this folder in Android Studio (current version with Android Gradle Plugin 8.7.3 support), allow Gradle sync, install Android SDK Platform 35, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Install and enable

1. Install the generated APK.
2. Open IIDX Controller Bridge.
3. Tap **Enable IIDX Controller Bridge**.
4. In Android Accessibility settings, enable the service.
5. Connect the SmartJoy adapter and open IIDX Mobile.

## Important limitations

- This is not a verified working APK; it is source code that must be built and tested on the target phone.
- Android may not deliver game-controller button events to an accessibility service on every device/OS build.
- Accessibility gesture injection is not equivalent to a native multi-touch controller driver. This proof of concept sends short taps for keys, not true held-key contacts. Long notes and tightly timed simultaneous chords may therefore be unreliable.
- The lane and scratch positions are estimated from the supplied 1152x1340 screenshot. Different display scaling, navigation bars, game layout, or rotation may require calibration.
- Start and Select are detected and consumed but are not assigned an action yet, to avoid accidentally opening menus.
- The code has not been tested with IIDX Mobile and does not guarantee compatibility with the game.
