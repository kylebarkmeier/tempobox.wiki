# Network play (DLNA/UPnP)

TempoBox speaks DLNA/UPnP in both directions over your Wi-Fi:

- **Send music to a renderer**: play your library on a smart speaker, AV receiver, TV, or anything else that advertises itself as a DLNA/UPnP renderer.
- **Play from a media server**: browse a NAS or server app (Synology/QNAP media server, miniDLNA, Plex, Jellyfin, and most others) and play its audio on the phone, through whatever the phone's current output is (headphones included).

The phone and the device must be on the same Wi-Fi network. Discovery runs only while the output picker or the Network screen is open, so it costs no battery the rest of the time.

## Sending to a speaker, AVR, or TV

1. Open Now Playing and tap the audio output button (the speaker icon).
2. Devices found on the network appear under **On the network**, below the phone's own outputs (Bluetooth, wired, USB). Give the list a few seconds to fill.
3. Pick one. The phone's player pauses and the renderer takes over from the current position.

While a renderer is playing:

- Play, pause, seek, next/previous and queue edits all keep working from the phone, the lockscreen and the widget; when a track ends, the queue advances on the renderer like it would locally (repeat one/all included).
- A volume slider for the renderer itself appears in the output picker.
- To come back to the phone, pick a local output (or Automatic) in the same picker.

If the renderer stops responding (powered off, left the network), TempoBox tells you and playback falls back to the phone.

**What to expect from renderers:**

- The renderer decodes the audio itself; TempoBox does not transcode. A speaker without a FLAC decoder will not play your FLAC files, whatever the phone could do with them.
- No gapless between tracks on renderers; there is a short gap at each track change.
- Some renderers ignore the initial seek, so a handoff mid-track may restart the track from the beginning on such devices.

## Playing from a NAS or media server

1. Open the navigation drawer and tap **Network**.
2. Servers found on the network are listed; tap one to browse its folders the way the server organizes them.
3. Tap a track to play it (or use its menu to queue it). It plays on the phone, through the current output.

Tracks played from a server are streams, not library rows: they have no ratings, play counts or scrobbles, tag editing does not apply, and they drop out of the saved queue when the app restarts. To get the full library treatment, copy the files onto the phone and add their folder in Settings.

## What is deliberately not supported

- **Google Cast**: the Cast sender library only works through Google Play services, which does not fit a sideloaded, no-Google app.
- **AirPlay**: there is no viable open-source AirPlay sender for Android.
- **SMB/CIFS shares**: browsing raw file shares needs credentials and a heavier client; every mainstream NAS also speaks DLNA, which is what the Network screen uses. If your NAS has a media server option, turn it on.

## The "Local network" permission (Android 17+)

Android 17 asks apps for permission before they may talk to devices on your Wi-Fi. The Network screen and the output picker show an **Allow** button the first time; without the grant they stay disabled and explain why. If you granted the permission from system settings while TempoBox was running and it still reports Android is blocking the search, fully close and reopen the app: Android applies the grant to new app processes only.

## Troubleshooting

- **No devices found**: confirm the phone and the device are on the same Wi-Fi network and not isolated from each other (guest networks and "AP/client isolation" router options block discovery). Close and reopen the picker or Network screen to search again. Some devices only respond while they are awake. On Android 17+, check the "Local network" permission (see above).
- **A renderer appears but won't play a file**: almost always a format the renderer can't decode. Try an MP3 to confirm, then check the renderer's supported formats.
- **Playback moved back to the phone by itself**: the renderer stopped answering (power, network, or the phone changed networks). Pick it again from the output picker once it is reachable.
- **Server shows no music**: the server decides what it exposes; check its media library settings and that it has indexed your audio folders.
