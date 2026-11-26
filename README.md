# Injective Hangman – Onchain Edition

A dependency-free static game (HTML/CSS/JS). Playable instantly, no wallet or account.

## Add the logo
Save the Injective logo image as `injective-logo.png` in the same folder as `index.html`. It is used on the entry gate, home screen, game bar, the share image and the favicon. If the file is missing, the logo is simply hidden.

## Deploy on Vercel
1. Put `index.html`, `injective-logo.png` and this README in a GitHub repo.
2. In Vercel: Add New > Project, import the repo.
3. Framework preset: Other. No build command, no output directory. Deploy.

Or drag the folder into https://vercel.com/new.

## Sharing on X with a screenshot
After every game (win or loss) the game draws a 1200x675 image of the finished board: gallows stage, word, keyboard states, score and result stamp, plus the game URL.
- Phones: the native share sheet sends the image and text to the X app.
- Desktop: X's web composer cannot accept an image from a link, so the image is copied to the clipboard and the composer opens. The player pastes it with Ctrl/Cmd+V. If the browser blocks clipboard access, the image is downloaded instead.
- "Save image" always downloads the PNG.

Showing the image automatically as a card preview when only the link is posted needs a server-rendered `og:image` (for example a Vercel function). It is not included here.

## Sound
All sounds are synthesized in the browser with the Web Audio API, so there are no audio files to host: door rumble and thud, button ticks, a stone thud and chime for right letters, a crack and crumble for wrong ones, win and lose jingles, and the stamp slam. The entry gate waits for a tap or key press because browsers block audio until the player interacts. A Sound On/Off button sits top right and the choice is remembered.

## Notes
- Modes: Quick Play, Daily Challenge (same word for everyone per UTC day), Category, Hard (4 attempts, 9+ letter words).
- Scoring: +100 per word, +20 per attempt left, +50 flawless.
- Stats and the scoreboard are stored in browser localStorage (demo mode). A shared global leaderboard needs a backend such as Supabase with server-side score validation.
- Fonts (Archivo Black, IBM Plex Mono) load from Google Fonts, with system fallbacks.
- To add words, edit the `WORDS` object at the top of the script.
