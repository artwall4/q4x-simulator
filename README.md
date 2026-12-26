# Q4X Flight School

A browser game that teaches the Q4X quadcopter's controls before flying the real drone. Twelve lessons, five race tracks, optional wind, Finnish and English, free flight, touch, mouse and keyboard.

Everything is in `index.html`; open it in a browser with internet access (it loads three.js r128 and a font). Lessons are the `L` array, race tracks and medal times the `RACES` array, Finnish texts are in `FI` (keyed by the English text) and in `<main lang="fi">`, flight behaviour is `phys()`, the garden and drone are in `build()`.

Keyboard: W/S up and down, A/D turn, arrows fly, Q compass button, E circle arrow (hold for the long press), F flip, T up arrow, L down arrow (hold for emergency landing), N wind, R restart, V view.

The on-screen controller is drawn from photos of the real JAMARA Q4X one. Functions follow its printed manual; the 3-second emergency stop was added from use of the real drone.

Races can be flown against a robot drone with four levels. `plan()` works out its flight before the start and `botTime()` sets its finishing times. It ignores the wind, cannot be bumped into and never enters the top three.


## Top three

Every device keeps its own times. On the claude.ai page they are also shared through the page's own database, where only the page owner's signed-in devices can save. Hosted elsewhere, such as GitHub Pages, they can be shared through Firestore so that anyone who plays can join. Until that is set up, times stay on each device.

### Set up Firestore

1. In the [Firebase console](https://console.firebase.google.com/), create a project. The free Spark plan is enough, and Google Analytics is not needed.
2. Open **Databases & Storage > Firestore** and choose **Create database**. Pick a location in Europe and **production mode**.
3. Open the **Rules** tab, replace everything with the contents of `firestore.rules`, and choose **Publish**.
4. In **Project settings > Your apps**, add a web app. Put its `projectId` and `apiKey` into the `FIREBASE` line in `index.html`. (Done for the project `q4x-simulator`.)

The two values are not secrets, since every visitor's browser gets them. The rules decide what visitors can do: read three times per track and add a time with a nickname of at most 12 letters and numbers. Nobody can change or delete a time through the game. To remove one, delete its document under `tracks > (track number) > times` in the console. Tracks are numbered from 0, and a `w` means wind.

The rules block common rude words in Finnish and English, and times faster than the drone can physically fly. The limits are `min` in `RACES` in `index.html` and `fastest()` in `firestore.rules`; keep them the same.

The game also refuses a time if the drone jumped, skipped a gate or changed the clock. It only sends times flown since the page was opened, and times edited in the browser storage are noticed and not shown. A skilled person can still send a made-up time that is slower than the limit, because every check runs in the player's own browser. Only a server that replays each flight could stop that.
