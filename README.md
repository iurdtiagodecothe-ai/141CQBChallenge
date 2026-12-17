# 141 CQB Challenge

A top-down, real-time tactics game for touch screens, built as a single HTML file (`index.html`).

You plan routes for a three-person entry team, then watch the raid play out. Pause at any time to change the plan.

## How to play

- Tap an operator, then drag to draw a route. Doors are kicked open on the way.
- **Flash**: tap a spot to throw a flashbang when the route ends.
- **Face**: tap to set which way an operator looks when stopped.
- **Hold**: make an operator wait at the end of their route until you press **GO!**
- Kill every hostile and reach each hostage before their guard executes them.

## Game modes

- **Squad**: command three operators, draw routes, pause and plan.
- **Solo**: one operator with 1 extra HP, 1 extra flashbang and fewer hostiles. While the game runs, touch and drag the map to steer live. Aiming is automatic.

## Features

- 4 handmade missions plus endless random buildings (Tour of Duty)
- 4 roles to choose from before each mission: Assault, Breacher, Marksman, Heavy
- Enemy vision, hearing and reactions; flashbangs blind enemies (and your own team)
- Sound effects, 1x/2x/3x speed

## Play in the browser

Turn on GitHub Pages (Settings, then Pages, branch `main`, folder `/ (root)`) and open the link in Safari. Use Share, then Add to Home Screen, to run it full screen.

## iPad / iPhone app (no Mac needed)

**Quick download:** the `downloads/` folder has a ready-built `CQBChallenge.ipa` (open it on GitHub and press Download raw file) and `141CQBChallenge-source.zip` (the whole project). Install the `.ipa` with Sideloadly (step 3 below). It is built from the version at the time and may be older than the code; the Actions build below always gives the newest.

The `App/` folder holds a small Swift wrapper that shows `index.html` full screen. GitHub builds it on a Mac server, the same way as the Apresenta app.

1. Open the **Actions** tab, choose **Build IPA**, then **Run workflow** (it also runs on every push). Wait for the green tick (about 5 to 10 minutes).
2. Open the finished run and download **CQBChallenge-ipa** from Artifacts. Unzip it to get `CQBChallenge.ipa`.
3. Install it on the iPad with Sideloadly (Apple ID, then Start).
4. On the iPad: Settings, Privacy and Security, Developer Mode, On. Then Settings, General, VPN and Device Management, trust your Apple ID.

With a free Apple ID the app expires after 7 days. Repeat step 3 with the same `.ipa`.

If the build goes red, open the run, click the failed step and send me the last lines.

## Files

- `index.html`: the whole game
- `App/`: Swift wrapper and app icon
- `project.yml`: describes the Xcode project (XcodeGen)
- `.github/workflows/build.yml`: build recipe

## Credits

Character and floor sprites are from the Kenney "Top-down Shooter" pack (https://kenney.nl), released under CC0 (public domain).
