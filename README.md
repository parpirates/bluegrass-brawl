# Bluegrass Brawl

A 3D platform fighter in a chunky retro style, made by **Bluegrass Pixel Co.** It runs in any modern browser on phones and computers. There's nothing to install.

- 20 original fighters, each with a Quick attack, a Power attack and a Special ability
- 20 Kentucky stages, from Mammoth Cave and Cumberland Falls to the Frankfort Capitol, a bourbon rickhouse and a Fort Knox gold vault (3 of them have moving platforms)
- Play against the CPU on Easy, Normal, Hard or Boss
- **Online matches for 2–4 players.** Share a code or link, no account needed
- Keyboard, game controller and touch controls
- Plays on phones in portrait or landscape. Rotate any time, even mid-match

## Play

Open the game's GitHub Pages link (see below). Tap **Fight**, pick your fighter, tap the **Stage** button to choose where to fight, pick a CPU level and tap **Fight!**

**On a phone:** it works in portrait or landscape. Landscape gives the biggest view.
- **Android:** tap **Full screen** on the title screen. It hides the browser bars and locks landscape.
- **iPhone:** tap **Share → Add to Home Screen**, then open the game from the new icon to play full screen.

| Action | Keyboard | Controller | Touch |
|---|---|---|---|
| Move / aim | A D W S or arrows | Left stick / D-pad | Left stick |
| Jump (twice for double) | Space | X | Green button |
| Quick attack | J or Z | A | A (red) |
| Power attack | K or X | Y | P (orange) |
| Special ability | L or C | B | B (blue) |
| Recovery leap | Up + Special | Up + B | Stick up + B |
| Shield | Shift or V | Shoulders | Yellow button |
| Pause | P or Esc | Start | II (top right) |

## Stages

| # | Stage | # | Stage |
|---|---|---|---|
| 1 | Bluegrass Pasture | 11 | Harlan Coal Mine (moving cart) |
| 2 | Derby Day Racetrack | 12 | Ohio River Steamboat (moving top deck) |
| 3 | Lexington Horse Farm | 13 | Big Four Bridge |
| 4 | Mammoth Cave | 14 | Fort Knox Gold Vault |
| 5 | Red River Gorge | 15 | Cumberland Gap |
| 6 | Cumberland Falls Moonbow | 16 | Kentucky River Palisades |
| 7 | Natural Bridge | 17 | Lake Cumberland Houseboats (moving rafts) |
| 8 | Frankfort Capitol | 18 | Shaker Village |
| 9 | Bourbon Rickhouse | 19 | Covered Bridge |
| 10 | Tobacco Barn | 20 | Bluegrass Festival |

In online matches the host picks the stage.

## Online play

1. One player taps **Online vs friend → Host a match** and picks a fighter.
2. The host gets a 6-letter code. Tap **Copy invite link** (or **Share** on phones) and send it to up to 3 friends.
3. Friends open the link (or type the code under **Join a friend**) and pick their fighters.
4. When everyone is in the lobby, the host taps **Start match**. Last fighter standing wins.

Notes:
- The host's device runs the match. Keep the host's page open and the screen on.
- Anyone who joins during a match watches it and plays in the next one.
- If a player leaves mid-match, their fighter is removed. If the host leaves, the match ends.
- Players connect directly to each other using [PeerJS](https://peerjs.com). The free PeerJS server only helps players find each other. Game data goes browser to browser.
- Some school or work networks block direct connections. If players can't connect, try a phone hotspot or home Wi-Fi.

## Put it on GitHub Pages (free)

1. Create a new **public** repository on GitHub (for example `bluegrass-brawl`).
2. Upload `index.html`, `manifest.json`, `icon.svg` and `README.md` (**Add file → Upload files → Commit**).
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. Wait a minute or two. Your game will be live at `https://YOUR-USERNAME.github.io/bluegrass-brawl/`.

Share that `https://` link with players. Invite links only work from the hosted page, not from a file opened on your computer.

## Credits

- 3D rendering: [three.js](https://threejs.org) (MIT license)
- Online connections: [PeerJS](https://peerjs.com) (MIT license)
- Fonts: Lilita One and Nunito from Google Fonts (SIL Open Font License)
- All characters, names and art in this game are original creations of Bluegrass Pixel Co.
