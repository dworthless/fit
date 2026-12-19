# Fit

A free, all-in-one fitness tracker that runs in your phone's browser and installs on your home screen. It tracks:

- **Workouts:** sets, reps, weight and cardio, with a rest timer, routines and strength charts
- **Food:** type what you ate ("200 g egg whites, 2 eggs, a pinch of cheese") and get calories, protein, carbs, fat and fiber
- **Kitchen:** fridge, pantry and freezer, a grocery list that fills itself when you run out, and highly rated recipes based on what you have
- **Daily checklist:** pills, vitamins and anything else you do every day
- **Progress:** body weight, calories over the week, workout counts
- **Settings (gear, top right):** turn tabs and Today cards on or off and reorder them, pick nutrients to track, rename meals, set units (lb or kg, miles or km, ounces or ml), theme, accent color, text size and more

Your data stays on your own phone, in your browser. Nothing goes to a server except the AI requests below.

---

## Part 1: Putting it on GitHub (Daniel)

1. On github.com, create a new **public** repository. GitHub Pages is free for public repositories. The name becomes part of the address:
   - Name it `fit` and the app lives at `https://YOUR-USERNAME.github.io/fit/`.
   - Name it exactly `YOUR-USERNAME.github.io` and the app lives at `https://YOUR-USERNAME.github.io/`, the shortest free address.
   - A custom domain like `fit.example.com` is possible too, but you have to buy the domain.
2. Click **Add file**, then **Upload files**, and drag in all of these files: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-1024.png`, `apple-touch-icon.png`, `favicon-64.png` and this `README.md`. Click **Commit changes**.
3. Go to **Settings**, then **Pages**. Under **Build and deployment**, pick **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or two, the app is live at the address above. Send that link to friends.

**Never put an API key in these files.** Anyone can read a public repository. Each person adds their own key inside the app (Part 2), and it stays on their phone.

To update the app later, upload the new `index.html`, then change the version (for example `fit-v2` to `fit-v3`) in `sw.js` and upload that too, so phones pick up the new version.

---

## Part 2: Setting it up (everyone)

### Add it to your home screen

- **iPhone:** open the link in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** open the link in Chrome, tap the **⋮** menu, then **Add to Home screen** or **Install app**.

### Turn on the AI features (free)

Food lookup, recipe search and reading old workout notes use Google's Gemini AI. It's free for personal use with your own key.

1. Go to **aistudio.google.com** and sign in with a Google account.
2. Open **Get API key** (or **API keys**) and create a key. You don't need to add a credit card for the free tier.
3. In the app, tap the gear (top right), then **AI**, paste the key and tap **Save**.

The app allows 50 AI lookups a day on each phone by default, so a free key won't run out. You can change that number in the same place. Google also sets its own daily free limits.

Your key is saved only in your phone's browser. Anyone holding your unlocked phone could find it in Settings, then AI.

### Bring in old workout notes from iPhone Notes

1. In Notes, open a workout note, select all the text and copy it.
2. In the app, open **Train**, then **Import from iPhone Notes**, and paste. You can paste several notes, or add screenshots.
3. Check the workouts it found, untick anything wrong, and tap **Save**.

### Keep a backup

Everything lives in your phone's browser, so clearing Safari's website data, or deleting the home screen app, erases it. The app reminds you every two weeks. Open Settings, then **Your data**, and tap **Copy backup** (paste it into a note) or **Save backup file**. To bring it back, paste it or choose the file on the same screen and tap **Restore**. You can also copy your workouts or food log as a spreadsheet.

---

## Good to know

- Calories and macros are AI estimates based on USDA reference values. Tap any food entry to correct it.
- Recipe search uses Google Search. A **Full recipe** button appears only when the link matches a page the search actually found. Otherwise you get **Search online**, plus a list of the pages the search looked at.
- Data doesn't sync between devices in this version. Use backup and restore to move it.
- Use the app only from the home screen icon. On iPhone, Safari and the home screen app keep separate data.
- Save foods you eat often with exact numbers in **My foods** (Food tab). Typing their name logs them instantly, with no AI needed.
