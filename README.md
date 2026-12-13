<div align="center">

<img src="docs/icon.png" width="120" alt="Lyrixia logo">

# Lyrixia

**Live lyrics for whatever is playing on your Windows PC, in fullscreen, on every monitor.**

Built by [Huzaifa Ahmed Khan](https://github.com/Huzaifakhan020), with AI-assisted development.

[**Download the latest release**](../../releases/latest)

</div>

![Fullscreen lyrics](docs/screenshots/fullscreen.png)

| Now playing | Styles |
|---|---|
| ![Now playing](docs/screenshots/now-playing.png) | ![Styles](docs/screenshots/styles.png) |
| **Backgrounds** | **Listening stats** |
| ![Backgrounds](docs/screenshots/background.png) | ![Stats](docs/screenshots/stats.png) |

## Features
- **20 lyric styles:** Cinematic, Neon, Ultra Minimal, Music Visualizer, Word Pop, Constellation, Vinyl, Aura, Karaoke, Typewriter and more
- **Backgrounds:** album artwork, solid, gradient, animated scenes and local live videos
- **Multi-monitor:** any number of screens, in sync
- **Screen border:** adjustable thickness, colour and rotation, with a beat-reactive glow
- **Timing tools:** click the current line, nudge by 0.5 s, or use the arrow keys
- **Scripts:** Hindi and Urdu in Roman, other languages in their original script
- **History and stats:** recently played songs and your top songs and artists of the week

## Supported players
Spotify, browsers such as Chrome, Edge, Brave and Firefox (including YouTube), and other players that report to Windows media controls.

## How it works
1. Windows media sessions report the current track.
2. Lyrixia searches LRCLIB, NetEase, Kugou and lyrics.ovh, scores the results and picks the best match.
3. Timed lines are shown in step with the song position.

## Install
1. Download the setup `.exe` from [Releases](../../releases/latest).
2. Run it and follow the wizard. Desktop and Start Menu shortcuts are created.
3. The app is not code-signed. If SmartScreen appears, choose **More info → Run anyway**.

**Requirements:** Windows 10 or 11 and an internet connection.

## Strengths and limitations
| Works best | Limitations |
|---|---|
| Popular songs with synced lyrics | New or regional songs may have no lyrics |
| Official audio and album versions | Music videos with intros or dialogue need a timing adjustment |
| Line-by-line styles | Word-by-word timing is estimated |
| Sources that already provide Roman text | Automatic Urdu-to-Roman conversion is rough |
| | Windows only |

NetEase and Kugou are unofficial endpoints and may stop working. Lyrics belong to their respective owners.

## Privacy
Track title, artist and related details are sent to the lyrics services. System audio is analysed on your PC for the glow and is not recorded or uploaded.

## Terms
Lyrixia is free to use. © 2026 Huzaifa Ahmed Khan. All rights reserved. The source code is not published.
