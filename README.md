# 🔍 Clip Detective

A browser guessing game: watch a 5-second clip from a TV series and guess which show it's from.

There are 50 series, each with three short clips. You play straight away in the browser, with no account. The fewer replays you need, the more points you score.

<img width="1680" alt="Clip Detective" src="https://github.com/user-attachments/assets/486139ef-6a32-42e5-94a6-2f78c65e3ce0" />

<br>

## How to play

1. On the home page, pick **series mode**. (**Movies mode** is a "coming soon" page for now.)
2. Press **play**. A random clip plays for 5 seconds, starting from a random point in the video.
3. Above the video, the show's title is shown with most of its letters hidden as `_`. Spaces and punctuation stay visible.
4. Type your guess and press **guess**. Once you start typing, the box suggests titles from the list.
5. Stuck? **Replay** plays the same clip again from the same point, 5 seconds longer each time.

| Rule        | Detail                                                                |
| ----------- | --------------------------------------------------------------------- |
| **Score**   | A correct guess earns 100 points, minus 25 for each replay you used.  |
| **Replays** | Up to 3 per clip: 10, 15 and then 20 seconds.                         |
| **Guesses** | Wrong guesses are listed in red. After 5, the game suggests skipping. |
| **Skip**    | Moves on to a new clip without scoring.                               |
| **Finish**  | The counter shows how many shows you've guessed. Guess all 50 to win. |

A show you've already guessed isn't picked again, and the same clip never plays twice in a row. Guesses must match the title exactly, ignoring case. Sound effects play for right and wrong guesses.

The game page blocks play, pause and seek from keyboard media keys, headphones and the OS media controls, so a clip can't be paused or rewound.

<br>

## Tech stack

| Part     | What                                                   |
| -------- | ------------------------------------------------------ |
| Frontend | React 18, TypeScript, Vite, React Router, Tailwind CSS |
| UI       | Headless UI (dialogs), Heroicons                       |
| Clips    | Firebase Storage                                       |
| Hosting  | Firebase Hosting (project `clipdetective-2b40e`)       |
| Tooling  | ESLint (typescript-eslint)                             |

```
ClipDetective/
├─ firebase.ts             # Firebase app and Storage, configured from env vars
├─ firebase.json           # Hosting: serves dist/, every path goes to index.html
├─ public/                 # correct.mp3, incorrect.mp3
└─ src/
   ├─ main.tsx             # routes: /, /series, /movies
   ├─ App.tsx              # home page
   ├─ pages/               # Series (the game), Movies (coming soon)
   ├─ components/          # ClipPlayer (game logic), NavBar, Modal, Footer
   └─ utils/
      ├─ SeriesUtils.ts    # the list of series and their clip files, random picks
      ├─ MoviesUtils.ts    # placeholder for movies
      └─ GeneralUtils.ts   # wait helpers
```

### How clips are stored

Each show in [`src/utils/SeriesUtils.ts`](src/utils/SeriesUtils.ts) has a title and three clip files in the root of the Firebase Storage bucket. File names are the title in Base64 plus `_1.mp4`, `_2.mp4` or `_3.mp4`, for example `c2hvZ3Vu_1.mp4` for "shogun". The game asks Storage for a download URL and plays it in a `<video>` element.

To add a show, upload its three clips with those names and add an entry to the `series` list.

The app doesn't sign anyone in, so the clips need to be publicly readable. Firebase Storage rules aren't in this repository; set them in the Firebase console to allow reads and deny all writes.

<br>

## Running it locally

Requires **Node 18+** and a Firebase project with Storage.

```bash
npm install
```

Create `.env` in the project root with your Firebase web app config (Firebase console → Project settings → Your apps). It's git-ignored. These values are a public client config, not secrets, and end up in the built app.

```bash
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

Then:

```bash
npm run dev        # http://localhost:5173
```

Without the config the page shows "error accessing firebase" and reloads.

### Other commands

```bash
npm run build      # type-check and build into dist/
npm run preview    # serve the build locally
npm run lint
```

There are no automated tests.

<br>

## Deploying

The site is hosted on Firebase Hosting. With the Firebase CLI:

```bash
npm run build
npx firebase-tools login
npx firebase-tools deploy --only hosting
```

`.firebaserc` points at the `clipdetective-2b40e` project.
