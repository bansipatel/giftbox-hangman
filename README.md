# Gift Box Balloon Hangman — Online Multiplayer

A 3-player Hangman variant: guess the word/phrase before all 6 balloons on the
gift box pop. One person hosts on a shared screen (laptop/TV); the other
players join from their own phone/laptop using a room code — like Codenames
or Jackbox.

Real-time sync is powered by Firebase (Firestore + Anonymous Auth). It's a
static site — no backend server to run — so it can be hosted for free on
GitHub Pages.

## 1. Create a Firebase project (one-time setup)

1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Add project**, give it a name (e.g. `giftbox-hangman`), and finish
   the wizard (you can disable Google Analytics, it's not needed).
3. In the left sidebar: **Build > Firestore Database > Create database**.
   - Choose any nearby region.
   - Start in **production mode** (we'll paste in our own rules in step 4).
4. In the left sidebar: **Build > Authentication > Get started**.
   - Under **Sign-in method**, enable **Anonymous**.
5. Click the gear icon > **Project settings** > **General** tab > scroll to
   **Your apps** > click the **</>** (web) icon > register an app (any
   nickname, no need to check the Hosting box).
6. Firebase will show a `firebaseConfig` object. Copy it — you'll need it in
   step 2 below.

## 2. Add your config to the code

Open `firebase-config.js` in this folder and replace the placeholder values
with the real ones from step 1.6:

```js
export const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "...",
};
```

(This key is safe to be public — it's how every Firebase web app works.
Firestore security rules, not a hidden key, are what protect the data.)

## 3. Publish the Firestore security rules

In the Firebase console: **Build > Firestore Database > Rules** tab, paste in
the contents of `firestore.rules` from this folder, and click **Publish**.

## 4. Host the page on GitHub Pages

If Claude set this up for you, the repo is already pushed and Pages is
enabled — check the repo's **Settings > Pages** for the live URL. Otherwise:

```
git init
git add .
git commit -m "Gift box balloon hangman"
gh repo create giftbox-hangman --public --source=. --push
gh api -X POST repos/<your-username>/giftbox-hangman/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

Your game will be live at `https://<your-username>.github.io/giftbox-hangman/`.

## How to play

1. Whoever is hosting opens the live URL and taps **Host on This Screen**.
   A 5-character room code appears.
2. Each of the other 2–3 players opens the same URL on their own device,
   taps **Join a Game**, and enters the room code + their name.
3. Once everyone's joined, the host taps **Start Game**.
4. Players take turns (rotating after every guess, right or wrong):
   - Tap a letter on the on-screen keyboard, or use your physical keyboard.
   - Or type a full guess for the whole word/phrase in the box and tap
     **Guess It** — only available on your turn.
5. Six wrong guesses pops all the balloons and ends the round. Solving the
   word/phrase first pops confetti and opens the gift box. The host can then
   tap **Play Again** for a new round with the same players.

## Notes / limitations

- This is a **client-only** app (no backend), which keeps it free and simple
  to host, but means a technically curious player could open browser dev
  tools and read the secret word directly from the synced data before it's
  guessed. Fine for a casual game among friends; just don't use it for
  anything where cheating actually matters.
- The word/phrase bank lives in `index.html` (`WORD_BANK`) — edit that array
  to add or remove entries.
