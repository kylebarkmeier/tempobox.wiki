# Voice commands

TempoBox has two voice paths:

1. **In-app voice commands** (recommended): a mic button inside TempoBox that needs no assistant at all. It always works, on any device, because nothing outside the app decides where your words go.
2. **"Hey Google" / Gemini requests and Android Auto voice search**: experimental. The app side is solid, but whether Google routes the request to a sideloaded app varies by device and by the ongoing Assistant-to-Gemini migration.

## In-app voice commands (no assistant)

Tap any of these to open the listening dialog:

- the **mic button in the Library top bar**,
- the **mic button on the home-screen widget**,
- the **"Voice command" Quick Settings tile**: pull down the notification drawer, tap the pencil to edit tiles, and drag *Voice command* in. One tap then starts listening from anywhere, even with TempoBox closed.

Say one of:

- "**play \<artist / album / playlist / genre / track\>**": same matching as the assistant path below
- "**shuffle \<something\>**": plays it with your configured shuffle flavor
- "**pause**", "**stop**", "**resume**" (or a bare "play"), "**next**" / "skip", "**previous**" / "go back"
- "**shuffle on**" / "**shuffle off**"
- "**repeat off**" / "**repeat all**" / "**repeat one**" (also "repeat this song", "loop")
- "**volume up**" / "**volume down**" (steps the renderer volume instead while you are casting to a network device)

The first tap asks for the **Microphone** permission. Listening uses your device's own speech recognizer (the same one the keyboard mic uses); TempoBox itself sends nothing anywhere. If the dialog says it did not understand you, it shows exactly what it heard, so you can see whether the recognizer or the command was the problem.

## Assistant / Gemini setup

There is nothing to configure inside TempoBox. You need:

1. **Google Assistant or Gemini** working on the phone (the Google app, signed in).
2. For the car: the Android Auto **"Unknown sources"** developer setting, since this build is sideloaded; see [[Android-Auto]] for the one-time steps.
3. Play something in TempoBox once after installing, so Android registers its media session.

Then say, phone or car:

- "Hey Google, **play \<artist\> on TempoBox**"
- "play \<album\> on TempoBox" / "play \<playlist\> on TempoBox" / "play \<genre\> on TempoBox" / "play \<track\> on TempoBox"
- "**shuffle** \<anything above\> on TempoBox": the word "shuffle" anywhere in the request turns on your configured shuffle flavor (anti-repeat by default; see [[Settings-Reference]]).
- "play music on TempoBox" with no name: resumes your persisted queue, or shuffles the whole library if there is nothing to resume. A voice request always plays something.

Android Auto's own search screen (the magnifier on the car display) goes through the same matching.

## How matching works

The recognized text is matched against your library, case- and accent-insensitive ("sigur ros" finds Sigur Rós):

1. Exact name match first, then substring, in this order: **playlist > artist > album > genre > track title**.
2. An artist request queues all of that artist's tracks in album order; an album plays in track order; a playlist plays in its stored order.
3. Mis-recognized names are matched only as far as substrings go. Fuzzy matching for names Google hears wrong is planned; until then, truly unpronounceable tags are hit-or-miss.

## Troubleshooting

Connect the phone over USB and watch the app's log while you speak:

```bash
adb logcat -s PlaybackService
```

- **A line like `Voice query 'allicorn' -> artist: Allicorn` appears**: the request reached TempoBox and matched. If it matched the wrong thing, the resolver is at fault; please open an issue with the query and the log line.
- **A line with `no match, falling back` appears**: the request arrived but nothing in your library matched the recognized text. Try a simpler name, or check how Google transcribed you (the Assistant/Gemini overlay shows its transcription).
- **No line at all**: Google never sent the request to TempoBox. That is the sideload limitation: Assistant/Gemini sometimes refuses to target apps it cannot verify on the Play Store, and the Gemini migration has made voice media control less reliable in general. Workarounds: use the in-app voice commands above (which do not depend on Google at all), use Android Auto's search screen (which does not depend on Assistant app targeting), or say the command while TempoBox is the most recent media app.

For the in-app mic, `adb logcat -s VoiceCommand` shows each utterance as the recognizer heard it and the command it parsed to.
