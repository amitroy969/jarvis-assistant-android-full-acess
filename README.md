# jarvis-assistant-android-full-acess
# JARVIS for Android

A voice-first personal assistant for Android that turns spoken commands into verified phone actions. This is an early build (Phase 1 and part of Phase 2). It has not yet been compiled or tested on a physical device.

## What works now
- Voice or typed commands, including chained ones: "flashlight on and volume up".
- Battery level, flashlight, media volume.
- Timers and alarms (through the clock app), web search, opening the dialer for a number (you press call).
- Opening apps by name and opening Wi-Fi, Bluetooth and hotspot settings.
- Hands-free mode: a visible microphone service that reacts when you say "Jarvis". It uses Android's speech recogniser, not a dedicated wake-word model, so it uses more battery and may beep between rounds.
- Animated JARVIS core, conversation log, text input, spoken replies.
- Honest reporting: success is only claimed when the result was checked. Otherwise JARVIS says it "asked Android" to do it.

## Not built yet
Document and PDF search, OCR, memory, on-device and online AI models, notification reading, accessibility-based tapping, biometrics, audit log, proactive briefings. See `ARCHITECTURE.md` for the plan.

## Install
**Easiest (no software needed):** follow the GitHub steps in `BUILD.md` to get `app-debug.apk`.
**Android Studio:** open this folder, sync Gradle, plug in an Android 10+ phone, press Run.

Android 10 or newer is required.

## Try these
- "What's my battery?"
- "Turn on the flashlight"
- "Volume down"
- "Set a timer for 5 minutes"
- "Set an alarm for 7:30 am"
- "Open Chrome"
- "Search for engineering mathematics lectures"
- "Call 9876543210"
- Say "stop" or "cancel" to silence JARVIS. Say "Jarvis, stop listening" in hands-free mode to turn the microphone off.

## Permissions
| Permission | Why |
|---|---|
| Microphone | Hear your commands |
| Foreground service (microphone) | Hands-free mode, always shown with a notification |
| Notifications | Show the listening indicator and Stop button |
| Set alarm | Create alarms and timers |

Nothing is recorded or stored, and the app has no internet permission of its own. Web search opens your browser.

## Android limits
Apps can't switch Wi-Fi, Bluetooth, hotspot or airplane mode on Android 10 and later, so JARVIS opens the right settings screen and you tap the switch. Hands-free mode must be started from the app screen, and some phone makers (Xiaomi, Oppo, Samsung) stop background services aggressively. Turn off battery optimisation for JARVIS if it stops listening.

## Project layout
- `agent/` command planner and orchestrator (plan, check, run, verify)
- `tools/` phone actions, one class each
- `voice/` speech recognition, speech output, hands-free service
- `ui/` Compose screen and animated core
- `ARCHITECTURE.md` design, Android restrictions, model choices, phases

## Tests
`./gradlew test` runs the planner tests.

## Troubleshooting
- **Build fails:** copy the red error text and report it.
- **No voice recognition:** install or enable Google's speech services and check microphone permission.
- **Flashlight "couldn't confirm":** another app may be using the camera.
