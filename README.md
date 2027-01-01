# Bloom — Your journey. Your pace.

Bloom is a mobile-first, installable Progressive Web App for personal wellbeing tracking. It is a static app: no build tools, package manager, server or account are required.

## Included in this build

- **Home and navigation:** calm, minimalist mobile interface; compact Home / My Day / Progress / Profile navigation; quick-add sheet; first-open welcome setup.
- **My Day:** shared selected date, horizontal week strip and full monthly calendar; daily overview and shortcuts to all trackers.
- **Food & nutrition:** breakfast, lunch, dinner and snacks; serving size; calories, protein, carbohydrates and fat; custom daily targets; edit and delete; daily and historical entries.
- **My Kitchen:** save and edit recipes, ingredient lists, methods, servings and per-serving nutrition; favourites; add recipe to food log; transfer ingredients to shopping list; categorised shopping list with tick-off.
- **Water:** custom daily goal; editable quick glass sizes; custom amount logging; illustrated filling bottle; daily totals and daily history.
- **My Care:** medication name, dosage, form, time, frequency, optional start/end dates and notes; edit medications; Taken / Skipped daily check-ins; chronological check-in history. No reminders or clinical advice.
- **Movement:** activity, duration, distance, estimated calories and notes; daily entries; weekly activity overview and history.
- **My Body:** starting, latest and goal weight; weigh-ins with dates; weight trend chart; waist, hips, bust and thighs; measurement history and initial/latest differences.
- **My Progress:** seven-day summaries and charts for movement, water and food.
- **Profile and settings:** name, metric/imperial units, personal nutrition and water goals, body goals, reset with confirmation.
- **Data interactions:** local persistence, historical date selection, editing, deletion with a short Undo option, and basic search across logged entries and recipes.
- **Offline app shell:** service worker and installable PWA manifest.

## Publish with GitHub Pages

1. Download and extract the ZIP.
2. Upload the **contents** of the `Bloom` folder into the root of your existing GitHub repository. Do not upload the outer folder as a nested folder.
3. Preserve the `src/` and `public/icons/` folders exactly.
4. Commit the changes to your publishing branch.
5. In GitHub, open **Settings → Pages** and use **Deploy from a branch**, branch `main`, folder `/ (root)` (if this is how the existing site is configured, leave it unchanged).
6. Open the published HTTPS site in Safari. Use Share → Add to Home Screen.

## Data, privacy and limitations

Bloom stores data in the browser's local storage on the device. It does not sync to an account or cloud service and this build does not include backup/export. Clearing browser/site data or losing the device can permanently remove entries. Keep this limitation in mind before relying on Bloom as the only copy of important records.

Food nutrition is manually entered; there is no searchable food database. Recipe nutrition is entered per serving rather than automatically calculated from an external food database. Medication tracking is a personal log only and does not provide reminders, dosage advice or medical advice. Goals are user-entered and are not recommendations.

The app is supplied as a full-featured first build of the agreed feature set, but it should still be opened and exercised on the published site and target iPhone before relying on it for important records. Google Fonts load when online; system fonts are used as a fallback offline.
