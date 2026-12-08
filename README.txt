# Princess Sumaiya — The Birthday Mission

A responsive 12-screen birthday experience built with plain HTML, CSS and JavaScript.

## Files
- `index.html` — all 12 screens and text
- `style.css` — black-and-gold royal design and animations
- `script.js` — navigation, quizzes, gift reveal, cake, confetti and original synthesized ambient notes

## Preview on Android with Termux
1. Extract this ZIP into a folder.
2. Open Termux and `cd` into the extracted folder.
3. Run: `python -m http.server 8000`
4. Open `http://127.0.0.1:8000` in your phone browser.

You can also open `index.html` directly, but a local server is more reliable.

## Personalize before sharing
Open `index.html` and edit the paragraph with `id="personalMessage"` and the sign-off `Your friend ♡`.
You can edit the funny questions and answer choices directly in the HTML.

## Important privacy note
This starter is a static website. Do not treat a hidden URL or a password prompt added only in browser JavaScript as real access control. If you want only invited people to access it, deploy behind hosting-level password protection or an authenticated server-side gate. Do not upload private photos or personal material to a public static folder.

## Music
The music button generates a gentle original ambient note sequence in the browser. Browsers require a user tap before audio can begin. It is not a recording of a commercial birthday song.
