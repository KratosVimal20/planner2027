# planner2027

A 2027 planner where each day is a hot-air balloon. Tick a habit, its stripes fill with colour and the balloon climbs.

## Use it

Download `index.html` and open it in a browser. It is one file and works without the internet.

- Everything saves by itself in that browser, on that device.
- Use **Settings > Download backup** now and then. **Load backup** brings it back, or moves it to another device.
- Clearing the browser's site data deletes the planner, so keep a backup.

## Install it as an app

Open https://planner2027.virney.com and choose **Install** in the Chrome or Edge menu, or **Add to Home Screen** in Safari on iPhone. The balloon logo comes from `icons/`, and `site.webmanifest` holds the app's name and icons. The app needs the internet to open.

## Phone and laptop in step

The hosted planner can also save to your own free Firebase database.

- Sign in with Google under **Settings > Your data**, or on the first screen of a new device.
- The database holds one document per month and one per image, under `planners/<your user id>/parts`.
- `firestore.rules` allows only one Google account. Put your address in place of `YOUR_GMAIL_ADDRESS` in the Firebase console, not in this public repository.
- The web config in `index.html` only identifies the project. The rules are what keep the data private.

## Pages

Today, Calendar, Health, Goals, Money, Vision board, Year in balloons, Monthly reset and Settings.

## Credits

Fonts: Young Serif and Figtree (SIL Open Font License). Icons: Phosphor (MIT).
