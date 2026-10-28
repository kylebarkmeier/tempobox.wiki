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

- "**play \<artist / album / playlist / genre / track\>**", "**put on \<something\>**": same matching as the assistant path below. If nothing matches, nothing plays and the dialog says so.
- "**shuffle \<something\>**": plays it with your configured shuffle flavor; "**shuffle everything**" / "**play my music**" take the whole library, and "**play something**" / "**play some music**" take it shuffled
- "**add \<artist / album / song\> to the queue**", "**queue up \<something\>**": appends it to the play queue (duplicates follow your queue setting; the dialog says how many were really added)
- "**play \<something\> next**", "**queue \<something\> next**": inserts it right after the playing track
- "**add \<something\> to playlist \<name\>**", "**add \<something\> to my \<name\> playlist**", "**add \<something\> to my \<name\>**": adds the match to that playlist
- "**add this to \<name\>**" (also "this song", "the current track"): adds the playing track to that playlist. Auto playlists refuse, since their rule picks the tracks; a network stream is refused too, since it is not a library track.

A sentence whose object is only a pronoun or filler ("queue up", "play this next", a cut-off "play my") is reported as not a command rather than guessed at. Names are matched ignoring punctuation, so "Mr Brightside" finds "Mr. Brightside" and "ACDC" finds "AC/DC".
- "**pause**", "**stop**", "**resume**" (or a bare "play"), "**next**" / "skip", "**previous**" / "go back"
- "**shuffle on**" / "**shuffle off**" (also "play shuffle", "put it on shuffle")
- "**repeat off**" / "**repeat all**" / "**repeat one**" (also "repeat this song", "loop")
- "**volume up**" / "**volume down**" (steps the renderer volume instead while you are casting to a network device)

The first tap asks for the **Microphone** permission. Listening uses your device's own speech recognizer (the same one the keyboard mic uses); TempoBox itself sends nothing anywhere. If the dialog says it did not understand you, it shows exactly what it heard, so you can see whether the recognizer or the command was the problem. If the phone is offline (airplane mode, no network), "could not make out any words" is the speech service missing rather than you mumbling, and the dialog says so; download the offline speech pack from the phone's language settings to listen without a connection. The dialog shows "Working…" while a command runs and then the real result for a moment before it closes: "Playing 12 tracks (artist: Lamb of God)", "Added 12 tracks to queue (artist: Lamb of God)", "Nothing in the library matched ...", "No playlist named ...", "Nothing to resume: the queue is empty".

## Assistant / Gemini setup

There is nothing to configure inside TempoBox. You need:

1. **Google Assistant or Gemini** working on the phone (the Google app, signed in).
2. For the car: the Android Auto **"Unknown sources"** developer setting, since this build is sideloaded; see [[Android-Auto]] for the one-time steps.
3. Play something in TempoBox once after installing, so Android registers its media session.

Then say, phone or car:

- "Hey Google, **play \<artist\> on TempoBox**"
- "play \<album\> on TempoBox" / "play \<playlist\> on TempoBox" / "play \<genre\> on TempoBox" / "play \<track\> on TempoBox"
- "**shuffle** \<anything above\> on TempoBox": the word "shuffle" anywhere in the request turns on your configured shuffle flavor (anti-repeat by default; see [[Settings-Reference]]).
- "play music on TempoBox" / "play something on TempoBox" with no name: shuffles the whole library. A name that matches nothing plays what is already queued, else your persisted queue, else shuffles the whole library. A voice request always plays something.

Android Auto's own search screen (the magnifier on the car display) goes through the same matching.

## How matching works

The recognized text is matched against your library, case- and accent-insensitive ("sigur ros" finds Sigur Rós):

1. Exact name match first, then whole words ("trip" finds "Road Trip", "2" finds "Song 2" but not "22"), in this order: **playlist > artist > album > genre > track title**.
2. Saying the kind searches it first: "**the artist** X", "**songs by** X", "**the album** X", "**my X playlist**", "**the song** X", "**genre** X". Useful when a playlist and an artist share a name. If that kind has no match, the other kinds are tried, and finally the words exactly as you said them, so "The Album Leaf" and "Songs from the Big Chair" still work.
3. "**X by Y**" looks for a title or album X by artist Y ("Thunderstruck by AC/DC"). A name that contains "by" ("Stand By Me") wins when it matches exactly.
4. Artists are matched as album artists first, then as track artists, so a featured singer who never has an album of their own is still reachable.
5. An artist request queues all of that artist's tracks in album order; an album plays in track order; a playlist plays in its stored order.
6. Mis-recognized names are matched only as far as whole words go. Fuzzy matching for names Google hears wrong is planned; until then, truly unpronounceable tags are hit-or-miss.

## Troubleshooting

Connect the phone over USB and watch the app's log while you speak:

```bash
adb logcat -s VoiceLog
```

- **A line with `outcome="Playing 12 tracks (artist: Allicorn)"` appears**: the request reached TempoBox and matched. If it matched the wrong thing, the resolver is at fault; please open an issue with the query and the log line.
- **A line with `no match; resumed the current queue`, `no match; resumed the saved queue` or `no match; shuffled the whole library` appears**: the request arrived but nothing in your library matched the recognized text. Try a simpler name, or check how Google transcribed you (the Assistant/Gemini overlay shows its transcription).
- **A line with `recognizer error 7` and "The phone is offline"**: the in-app dialog ran while the phone had no network (airplane mode is the usual cause, and a quick-settings tile can be hit through the lock screen). Nothing you said reached the speech service. Check the status bar, or install the offline speech pack.
- **No line at all**: Google never sent the request to TempoBox. That is the sideload limitation: Assistant/Gemini sometimes refuses to target apps it cannot verify on the Play Store, and the Gemini migration has made voice media control less reliable in general. Workarounds: use the in-app voice commands above (which do not depend on Google at all), use Android Auto's search screen (which does not depend on Assistant app targeting), or say the command while TempoBox is the most recent media app.

The same tag shows the in-app mic: each utterance as the recognizer heard it, the command it parsed to, and what happened.

### The voice log

Every voice request is also written to a file inside the app's private storage (outside Android's backup, since it holds what you said), so it is still there after logcat has moved on. One line per request: time, where it came from (`dialog`, `assistant-intent`, `session:<package>` for any other controller including Android Auto's own voice requests, `auto-search`), what the recognizer heard and its other guesses, the command it parsed to (or `none`), and what actually happened. From a debug build:

```bash
adb exec-out run-as com.tempobox.debug cat no_backup/voice/commands.log
```

The file is capped at 256 KB; the previous generation is `no_backup/voice/commands.log.1`. A line such as

```
2026-10-25T19:02:11.4-04:00 source="dialog" heard="add lamb of god to the Q" alternatives=["at lamb of god to the queue"] command="AddToQueue(query=lamb of god)" outcome="Added 12 tracks to queue (artist: Lamb of God)"
```

tells you the recognizer's spelling, that the grammar understood it, and what the app did with it. `command=none` means the words did not form a command; the `heard` text shows what to say differently (or what phrase the grammar should learn).
