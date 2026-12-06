<p align="center">
  <img src="icons/icon-192.png" width="120" alt="Sticky Bolt icon">
</p>

<h1 align="center">Sticky Bolt</h1>

<p align="center">
  A stick-figure fighting game on a retro green screen, with full-color fire, lightning, ice, void and blood effects.<br>
  30 weapons · flying · super-move cutscenes · vs CPU or 2 players on one device.
</p>

<p align="center">
  <img src="docs/screenshots/title.png" width="640" alt="Title screen">
</p>

## Features

- **4 fighters**, each with a special power: Blaze (fireball), Volt (thunder), Frost (ice spikes that freeze) and Shade (teleport and slash).
- **30 weapons** to choose from. Every player picks 2 and switches between them during the fight.
- **Super-move cutscenes**: a dramatic close-up of the fighter powering up before the special fires.
- **Flying**: tap up twice to take off.
- **Blocking, ducking, combos, leg sweeps and flying kicks.**
- **Retro LCD look** with colored effects, screen shake, hit-stop and blood that stains the floor. Blood can be turned off in Options.
- **Plays anywhere**: keyboard on a computer, or on-screen controls on a phone in landscape.
- **Installable app (PWA)**: add it to your home screen and play offline.
- No build step, no dependencies. The whole game is one `index.html` file.

## Screenshots

| Weapon picker | Shotgun |
|---|---|
| ![Weapon picker](docs/screenshots/weapons.png) | ![Shotgun](docs/screenshots/shotgun.png) |
| **Super-move cutscene** | **Tesla gun** |
| ![Super move](docs/screenshots/super-move.png) | ![Tesla gun](docs/screenshots/tesla-gun.png) |

## Controls

### Keyboard

| Action | 1 player | 2 players: P1 | 2 players: P2 |
|---|---|---|---|
| Walk | ← → or A D | A D | ← → |
| Jump | ↑ or W | W | ↑ |
| Fly | ↑ ↑ (tap twice fast) | W W | ↑ ↑ |
| Kneel / duck | ↓ or S | S | ↓ |
| Block | hold away from the enemy | | |
| Strike / charge power | Space, F, Z or J | F | L |
| Use weapon | E or C | G | K |
| Swap weapon | hold the weapon key | | |
| Pause / back | Esc or X | | |

### Phone

Turn the phone sideways. Use the pad on the left to move. The **A** button strikes, and the orange **WPN** button above it uses your weapon (hold it to swap). In 2-player mode each player gets their own pad and buttons on their side of the screen.

### Moves

| Move | How |
|---|---|
| 3-hit combo | Tap A three times |
| Leg sweep | Down + A |
| Flying kick | Jump, then A |
| Diving kick | While flying, A |
| Special power | Hold A until the power bar says MAX, then let go |
| Block low attacks | Kneel and hold away |

Kneeling ducks under punches and the fireball. Flying drains the white bar under your power bar, which refills on the ground.

## Weapons

| Type | Weapons |
|---|---|
| Melee | Knife, Machete, Axe, Katana, Spiked Bat, Sledgehammer, Chainsaw, Scythe, Mace, Whip |
| Guns | Pistol, Revolver, SMG, Assault Rifle, Shotgun, Sniper, Minigun, Crossbow |
| Energy | Laser Gun, Railgun, Plasma Cannon, Tesla Gun, Freeze Ray, Flamethrower |
| Thrown / explosive | Throwing Knives, Shuriken, Grenade, Rocket Launcher, Boomerang, Spear |

Guns, energy and thrown weapons have limited ammo that refills every round. Melee weapons and the boomerang never run out.

## Run it locally

Open `index.html` in a browser. To test the installable-app features (they need a web server), run:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Put it online with GitHub Pages

1. Create a new repository on GitHub and upload all the files in this folder (keep the folder structure).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

On a phone, open that link and choose **Add to Home Screen** to install Sticky Bolt with its smiley icon.

> When you change `index.html`, also change `CACHE` in `sw.js` (for example `sticky-bolt-v2`) so installed copies pick up the update.

## Project structure

```
sticky-bolt/
├── index.html             # the whole game: HTML, CSS and JavaScript
├── manifest.webmanifest   # app name, icons and landscape orientation for installing
├── sw.js                  # service worker for offline play
├── favicon.ico
├── icons/                 # app icons (regular and maskable) + original icon photo
├── docs/screenshots/      # images used in this README
├── .nojekyll              # tells GitHub Pages to serve files as-is
├── LICENSE
└── README.md
```

## Play a friend nearby (no internet needed)

Choose **VS Friend (Nearby)** on the main menu. Two phones connect directly to each other over Wi-Fi. They pair by scanning each other's QR code, so there's nothing to type and no server.

1. Put both phones on the **same Wi-Fi**, or turn on one phone's **mobile hotspot** and join it with the other phone. Mobile data and internet aren't needed.
2. Both players open the game. It must have been opened once while online, so it's saved for offline play. Installing it to the home screen is easiest.
3. Player 1 picks **Host Nearby (QR)**. Player 2 picks **Join Nearby (QR)**. Allow camera access when asked.
4. Hold the phones **screen to screen**. Player 2's camera scans Player 1's code, then Player 1's camera scans the new code on Player 2's screen.
5. The game says **CONNECTED!** and goes straight to fighter select.

Tips:
- **Flip Cam** switches between the front and back camera. It starts on the front camera so both screens can face each other.
- On a computer, tap or click the QR code to copy it as text. The other player can then use **Paste Code**, so two laptops can pair without cameras.
- If it says **NO LINK**, check that both devices are on the same network and press **Retry**. Some public or office Wi-Fi blocks devices from talking to each other. A phone hotspot avoids that.
- The QR maker and reader are built into `index.html`. Android Chrome also uses its own fast scanner when it's available.

How it works: the two browsers open a WebRTC data channel. Each QR code carries one side's connection details, shortened to about 100 characters.

**Bluetooth:** browsers don't allow games to connect two phones over Bluetooth. Web Bluetooth only talks to gadgets like heart-rate monitors, and iPhones don't support it at all. Wi-Fi or a hotspot is the closest option, and it works without internet in the same way.

The Claude-hosted version of the game also has **Online Room** modes with a 4-letter code, using Claude's shared-room feature. Those modes only appear there.

## License

[MIT](LICENSE). Put your name in the `LICENSE` file.
