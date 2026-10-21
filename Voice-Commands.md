# Voice commands

TempoBox answers "Hey Google" media requests and Android Auto's voice search. The feature is experimental: the app side is solid, but whether Google routes the request to a sideloaded app varies by device and by the ongoing Assistant-to-Gemini migration.

## Setup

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
- **No line at all**: Google never sent the request to TempoBox. That is the sideload limitation: Assistant/Gemini sometimes refuses to target apps it cannot verify on the Play Store, and the Gemini migration has made voice media control less reliable in general. Workarounds: use Android Auto's search screen (which does not depend on Assistant app targeting), or say the command while TempoBox is the most recent media app.
