# spinapp

Spin class coach: a phone-sized web app for indoor cycling classes.

- Ten ready-made classes, each listing every song with its gear, cadence and arm, band or ab cue
- Classes grouped by equipment (weights, bands, mixed, ride only), with a Favorites section that stays open
- Class mode: song-by-song countdown timer that keeps the screen awake and reads cues aloud
- Gear change alerts: rising or falling chime, spoken prompt and banner, with exact times settable per song
- Move change alerts for arm, band and ab songs: a three-note chime, the new move read aloud and shown on screen
- Lock-screen beeps: every gear and move beep as an audio track that keeps playing with the phone locked, with the class shown on the lock screen
- Flash (on by default): the whole screen lights up in a color at every change (gear up, gear down, new move, 10-second warning, new song) with the time and the change in large text, for riders who can't hear the prompts
- The current change shows in large text under the time until the next one
- Form tips on the Dim screen for the current exercise
- On-bike stretches prompted during warm-up and cool-down songs
- Built-in classes balance seated and standing riding (standing choruses, alternating sprints, standing climbs)
- Song lengths taken from Spotify's catalog where available
- Dim: blacks out the screen during class while the clock, beeps and voice keep going
- Waits for the music: the class starts when you tap Music started, when the microphone hears the music, or, inside Claude with Spotify connected, when a class song starts playing
- Spotify sync (inside Claude): follows the song and position Spotify is playing, and pauses when Spotify pauses
- Mark change: tap at each real chorus, bridge or move change to save exact prompt times for that song
- Playlist links: each class can open its playlist in Spotify, Apple Music or another app
- Bike picker (Keiser, Peloton, Schwinn IC4, Echelon, Life Fitness, knob bikes, or any other bike by its top resistance level) that converts gear cues to that bike's scale
- Edit any class, copy it, or build your own (saved in the browser)
- New classes from a description: pick a style, equipment and length (15–90 min) and Claude drafts the class
- Change parts with Claude: tick songs, say what to change, review and apply
- Music page: play links for Spotify, Apple Music, Amazon Music, YouTube Music, Tidal, Deezer and Pandora, plus Spotify playlist building through Claude's Spotify connector
- Collapsible left side menu, gear chart and tips for arms, abs, bands and other gear
- Fits any screen: one column on phones, grids on tablets and desktops, side-by-side class mode in landscape
- Meets WCAG 2.2 AA for contrast, text size, targets and reflow

Live at https://kellielingle-hue.github.io/spinapp/

On iPhone: open that link in Safari, tap Share, then Add to Home Screen. It opens full screen with its own icon and works offline once loaded.

The app is `index.html`; `manifest.webmanifest`, `sw.js` and `icons/` make it installable and available offline. The Claude, voice and Spotify features work when the page runs as a Claude artifact.
