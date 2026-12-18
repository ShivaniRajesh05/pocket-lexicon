# Pocket Lexicon (Android)

Offline English dictionary (~147,000 entries from Princeton WordNet 3.1, IPA from CMUdict).
All app code is in `www/index.html`; the word list is `www/dict.txt`.

## Get an APK (no Android Studio needed)
1. Create a free GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab, run **Build Android APK** (it also runs on every push).
3. When it finishes, download the `pocket-lexicon-apk` artifact, unzip, copy `app-debug.apk` to your phone and open it
   (allow "install unknown apps" when asked).

## Build locally instead
Needs Node 22+, JDK 21, Android Studio.
    npm install
    npx cap sync android
    npx cap open android      # then Build > Build APK(s)
After editing `www/`, run `npx cap sync android` again.

## Customizing
- Themes: add built-in ones to the `THEMES` list near the top of the script (4 colours each); users can also create themes in the app under ⚙.
- Page-flip: `oN`/`oP`/`inn` keyframes and `go()`.
- Sounds: the `FX` table (one entry per action: tap, key, tab, pick, hear, slow, save, del, theme, err, on, off) plus flip and open in `snd()`. Voice/speed: `say()`.
- Data format of `dict.txt`, one entry per line, sorted by lowercase word:
  `word<TAB>/ipa/<TAB>pos|meaning|example~pos|meaning|example`
- App name/icon/id: `capacitor.config.json`, `android/app/src/main/res/`.
