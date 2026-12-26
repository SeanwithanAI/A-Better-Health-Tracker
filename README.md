<div align="center">

<img src="docs/logo.svg" width="96" alt="A Better Health Tracker logo">

# A Better Health Tracker

**Food, Nutrition, Weight & Workouts: a Cronometer-style food diary and lifting log in one file**

![Version](https://img.shields.io/badge/version-2026--12--26-059669)
![Single file](https://img.shields.io/badge/single%20file-HTML-047857)
![No account needed](https://img.shields.io/badge/no%20sign--up-required-334155)
![PageVault ready](https://img.shields.io/badge/PageVault-ready-2563eb)
![License: MIT](https://img.shields.io/badge/license-MIT-16a34a)

**[▶ Open it online](https://seanwithanai.github.io/A-Better-Health-Tracker/)** · nothing to install · your data stays on your device

*by SeanwithanAI*

</div>

![Diary: calories ring split by protein, carbs and fat, macro bars, and the day's meals](docs/screenshots/diary.png)

---

## Overview

A Better Health Tracker (formerly A Better Food Tracker) is a food diary in the spirit of Cronometer, with a lifting log built in: log what you eat, see calories, macros and more than 35 vitamins and minerals against your own targets, and keep an eye on water and weight. Scan a barcode, search USDA and Open Food Facts, or snap a photo of your plate and let AI work out what's on it. Pick lose, maintain or gain and your calories and macros balance themselves, with a date for when you'll reach your goal weight. Plan your meals for the week with your own recipes, log a planned meal in one tap, follow a Workout A / Workout B plan, log the weight and reps for every set, and see whether each lift is improving. It's all in one HTML file, with nothing to install and no sign-up.

## Features

- **A modern, phone-first design.** A bottom tab bar (Diary, Trends, Weight, More) with a big **+** that opens one menu for everything you can add: food, barcode, snap meal, quick add, water, exercise, lifting, weight and a note. A week strip to jump between days (dots mark the days you logged), cards, and pop-ups that slide up from the bottom. Computers keep the tabs along the top.
- **Daily diary.** Breakfast, lunch, dinner and snacks (rename them or add your own), with times. An energy summary with Consumed (split by protein, carbs and fat), Burned and Remaining rings, bars for energy and each macro, fiber, and your P/C/F split.
- **Nutrient targets, like Cronometer.** Energy, carbs (net carbs, sugars, added sugars), fats (saturated, mono, poly, trans, omega-3, cholesterol), protein, 13 vitamins and 11 minerals, each as a bar against your target. Each row shows the amount against your target, a percent badge and how much is left. **Warning colors:** calories, carbs, fat and limits (sodium, saturated fat, added sugar, cholesterol, caffeine, alcohol) turn yellow at 50%, orange at 75% and red at 100% with "stop for today"; things to reach, like protein, fiber and vitamins, turn green when you get there. Choose all nutrients or turn it off in Settings, and change the percentages. Closed groups show how many are near or over. Tap any nutrient to see which foods it came from and your best sources of it.
- **Scan barcodes.** On phones and computers with a camera, scan live. Where the browser can't use the camera live (PageVault over plain http), take a photo of the barcode and the app reads it. Or type the number. Reads EAN-13, UPC-A, EAN-8 and UPC-E. Products come from Open Food Facts, then USDA's branded foods, then the NIH supplement database. When a product is known by name but has no nutrition facts anywhere, the name and brand are filled in for you, ready to snap the label.
- **Search millions of foods and supplements.** USDA FoodData Central (whole foods with every vitamin and mineral, and branded foods), Open Food Facts (packaged foods worldwide) and the NIH Dietary Supplement Label Database (over 200,000 US vitamins, probiotics and other supplements, with their full Supplement Facts), plus a built-in list of common basics that works offline.
- **Snap a meal with AI.** One tap copies ready-made instructions and opens the AI chat; attach a photo of your meal (or just describe it), send, then paste the reply back. Works with ChatGPT, Gemini, Copilot, Hermes or any AI chat that reads photos. Each food comes in as its own item with grams, calories, macros and micronutrients; change the grams and the numbers follow, or edit the numbers yourself. With an OpenAI, Google or Anthropic API key in Settings it's fully automatic: take the photo and the foods land in your diary. Also reads nutrition labels for products that aren't in any database.
- **Your own foods and recipes.** Create foods from a label (per 100 g or per serving), add portions like "1 cup" or "1 bar", favorite them, and build recipes from any foods with a number of servings, or type in a recipe's per-serving numbers yourself (handy for a family recipe you already know the nutrition of). Save a whole meal as a recipe in one tap.
- **Quick add** for when you only know the calories and macros.
- **Quick-add under each meal.** Each day's planned meals sit under the matching meal in your diary, one tap to log. Rather see what you had the day before? Switch it in **Settings → Quick-add under each meal**: each item from that meal the day before (or the last day in the past week you logged it), or all of them at once.
- **Copy meals and days.** Copy yesterday's breakfast, copy a meal to another day, or copy a whole day.
- **Lose, maintain or gain: macros balance themselves.** Pick a deficit, maintenance or a surplus and how fast, and your calories and macros are worked out and kept in balance. **Balanced** adapts to the goal: in a deficit, protein goes up (2 g per kg, based on your goal weight) to keep muscle and keep you full and fat sits at 25%; at maintenance it's 1.6 g per kg and 30% fat; in a surplus, 1.8 g per kg with more carbs. Or choose **High protein**, **Lower carb**, **Keto** or **Custom** (grams or percent). A bar shows the split, with grams per pound or kilo.
- **Accurate calorie targets.** Resting energy from Mifflin-St Jeor, or Katch-McArdle when you log your body fat %. Targets use your smoothed trend weight, not one day's scale reading. **Learns your real maintenance:** after 2 weeks of logging and weighing in, it compares what you ate with how your weight actually moved (a best-fit line through your weigh-ins) and shifts your targets toward it, ignoring days that weren't fully logged and never double-counting exercise. It warns you about rates over 1% of body weight a week, targets below safe minimums, and a goal weight on the wrong side, and suggests switching to Maintain when you get there.
- **When you'll reach your goal.** The Weight tab shows the date you'll hit your goal weight at your planned rate and at the pace your weigh-ins actually show, how far along you are, and a chart projecting both lines to your goal. The diary shows the date too.
- **Targets worked out for you.** Vitamin and mineral targets from the US Dietary Reference Intakes for your age and sex, each one adjustable. Choose whether exercise calories add to your budget, or set your own calorie target.
- **Water.** One tap per glass, with a daily target.
- **Workouts and lifting, with the right calorie number.** Log lifting, circuit training, treadmill, running, walking, cycling, rowing, swimming, HIIT and more. Add what you know (minutes, average heart rate, speed and incline, distance, how hard it felt, your watch's number) and it shows every estimate side by side and recommends the most accurate one: speed and incline for walking and running (ACSM equations), heart rate for steady cardio, and effort for lifting, where heart rate reads high. Estimates count only the calories on top of resting, since your target already includes those. Log your lifts (sets × reps × weight) with total volume, and save workouts like "Workout A" to log them in one tap with last time's weights filled in.
- **Import from Apple Health.** Bring in weigh-ins (with body fat and waist), water, your height and age, and Apple Watch workouts from the Health app's export, all read on your device. Workout calories are worked out from what the watch measured (pace and elevation for walks and runs, heart rate for other cardio, the activity's average for lifting), not taken from Apple, whose number is kept only to compare. A workout you already logged by hand, or from the lifting log, gets the watch's numbers instead of a second entry.
- **Meal plan.** Your go-to meals with their recipe, ingredients, calories and macros, and how many times a month you have each. **This week** spreads them across the days (a meal planned 15 times a month shows up about every other day), marks prep days (a step that starts with "Sunday batch cook"), and lets you swap a day's meal for another. Each day's planned meals sit under the matching meal in your diary: tap to log, or ✎ to change it first. Link a meal's ingredients to real foods and its nutrition (every nutrient, not just calories and protein) comes from them; when you log it you can swap an ingredient for what you actually used, change an amount or add one, for that time only or for good. Meals for guests stay out of your own week. Bring your meals over from A Better Ledger's grocery plan, where the shopping list and grocery budget stay.
- **Lifting log with progress.** Keep a Workout A and Workout B plan (exercise, sets × reps, rest, weight and how to do it), and log the weight and reps for each set after a session, with last time's numbers shown. Each lift is graded against last time (improving, the same or down, with an estimated strength change) with what to try next, like "every set hit 12: go up one weight". Logging a workout also adds its calories to that day's exercise. **Copy for AI** turns your plan, the last 8 weeks of lifts, your recent calories, protein and weight into text to paste into any AI chat for advice on your next weights. Bring your plan and log over from A Better Life Tracker with one backup file.
- **Weight.** Log weight, body fat and waist. A smoothed trend line takes out day-to-day water swings, with your weekly change, BMI, lean mass (with body fat %), and your real maintenance calories worked out from what you ate and how your weight moved.
- **Trends.** 7 days to a year: average calories and protein, days logged, calories against target, macros over time, weight, water, average nutrients against targets, and your most logged foods.
- **Copy for an AI chat.** Turn a day or a range into text to paste into an AI chat for coaching or a second opinion. The app never sends it anywhere.
- **Import from Cronometer.** Bring over your food entries, exercises, weigh-ins and notes from Cronometer's data export. See [Moving from Cronometer](#moving-from-cronometer).
- **Notes and day complete.** A note for each day, and mark days complete.
- **Day or Dark,** metric or US units, and made for phones first.
- **Ask AI about your data.** Tap **Ask AI**, pick an example question or write your own (like "I have 150 calories left and it's 3 PM, what should I eat?" or "Am I missing any food groups?"), and copy it with a short summary to paste into any AI chat. Your name, exact age, exact weight, notes and brand names stay out, and recipes you named become codes like "Recipe A". You see the exact text first, and the app never sends it anywhere. Paste the answer back to see your real names again.
- **Backup and restore,** a CSV of every food entry, and a reminder when you haven't backed up in a week (outside PageVault).
- **Download app + data.** In **Settings**, one click downloads a .zip with this version of the app, a backup of your data, and a short note on how to restore it.

## Screenshots

| Nutrient targets | Trends |
|---|---|
| ![Nutrient targets: bars for every nutrient against your targets](docs/screenshots/nutrients.png) | ![Trends: average calories and protein, calories against target, macros over time](docs/screenshots/trends.png) |

| Weight and goal date | Macros for your goal |
|---|---|
| ![Weight: the goal card with the dates at your planned rate and at your actual pace, trend weight and weekly change](docs/screenshots/weight.png) | ![Macros: Balanced, High protein, Lower carb, Keto or Custom, with the split in grams and percent](docs/screenshots/macros.png) |

| Snap a meal with AI | Scan a barcode |
|---|---|
| ![The AI's estimate of a meal, each food with grams you can change](docs/screenshots/photo.png) | ![Scanning a barcode, or typing the number](docs/screenshots/scan.png) |

| Meal plan | Lifting progress |
|---|---|
| ![Meal plan: this week's breakfast, lunch, snack and dinner, and your meals with calories and protein](docs/screenshots/meals.png) | ![Lifting: this week's lifts graded against last time, with what to try next](docs/screenshots/lifting.png) |

| Workout calories |
|---|
| ![Calories for a treadmill run estimated from pace and incline, heart rate, effort and a watch, with the recommended one picked](docs/screenshots/exercise.png) |

<sub>Screenshots with sample data.</sub>

## Getting started

1. Open `A-Better-Health-Tracker-<date>.html` in any modern browser, open the [web link](https://seanwithanai.github.io/A-Better-Health-Tracker/), or open it from **PageVault**.
2. Go to **Targets**, enter your age, height and weight, and pick **Lose**, **Maintain** or **Gain** and a goal weight. Your calories, macros and nutrient targets fill in, with the date you'll reach your goal.
3. Tap **+** to add food: search, scan a barcode, or snap a photo of your meal.
4. Weigh in on the **Weight** tab, ideally at the same time each morning.
5. Planning meals? Open **More → Meal plan** to add your recipes, or import them from A Better Ledger.
6. Lifting? Open **More → Lifting** to set up Workout A and B, or import them from A Better Life Tracker.

No account and no tracking. The app only goes online for the lookups you use: food search and barcodes from [USDA FoodData Central](https://fdc.nal.usda.gov) and [Open Food Facts](https://world.openfoodfacts.org), and meal photos if you add an Anthropic API key. Everything else works offline.

## Logging meals from a photo

Works with any AI chat that can look at photos: ChatGPT, Gemini, Copilot, Hermes or another one. The first time, the app asks which one you use; change it any time in **Settings → AI**.

**Without a key (with your free AI chat account):**
1. Tap **Snap meal** (or **📷 AI** under a meal). Add a short description if you like ("7 oz chicken, 1¼ cup rice").
2. Tap **Copy instructions & open**. Your AI chat opens and the instructions are on your clipboard; paste them if they aren't filled in already.
3. Attach a photo of your meal and send. The reply is a short block of data.
4. Copy the whole reply, come back, and paste it in the box. Check the foods and grams (tap **Edit numbers** to change calories or macros), then **Add to diary**.

**With an API key (automatic):** in **Settings → AI**, choose OpenAI, Google (Gemini) or Anthropic, and paste a key from [platform.openai.com](https://platform.openai.com/api-keys), [aistudio.google.com](https://aistudio.google.com/app/apikey) or [console.anthropic.com](https://console.anthropic.com/settings/keys). Then **Take a photo** puts the foods straight into your diary for review. You pay that company per use (usually around a cent a photo). The key is kept in the app's data (on your device, or on your PageVault server) and is sent only to that company. You can change the model; leave it empty for the default. Some browsers block this inside PageVault; the copy & paste way always works.

The same works for labels: **📷 Read the label with AI** reads a Nutrition Facts or Supplement Facts label when a barcode isn't in any database.

Photo estimates can be off by 20% or more. Weigh portions when it matters, and change the grams before adding.

## Moving from Cronometer

1. In Cronometer on the web, go to **Settings → Account → Export Data**.
2. Export **Daily Nutrition** and **Servings** (your food entries), and if you want them, **Exercises**, **Biometrics** and **Notes**. Pick the date range you want.
3. In the tracker, go to **Settings → Import a backup, Cronometer, Life Tracker or Ledger files** and choose all the .csv files at once.

If your Servings export includes nutrients, each food comes over on its own with its full nutrients, meal and time. If it only lists the foods, each meal comes over as one entry named after its foods, with the meal's exact totals from Daily Nutrition. Water logged as food goes on the water tracker. Weights come over in your chosen units. Importing the same files again doesn't add duplicates.

## Importing from Apple Health

1. On your iPhone, open the **Health** app, tap your picture (top right), then **Export All Health Data**. Save the **export.zip** to Files.
2. In the tracker, open **More → Import from Apple Health** (also in **Settings**, on the **Weight** page, and in **+ → Exercise**) and pick export.zip (or the export.xml inside it).
3. Pick a range (30 or 90 days, the year, or everything) and what to bring in, then tap **Import**:
   - **Weigh-ins**, with body fat and waist when Health has them. The first reading of each day is used, like a morning weigh-in. Days you already logged keep your weight and only get a missing body fat or waist.
   - **Water**, for days you haven't logged water here.
   - **Height and age**, offered only when they differ from your settings.
   - **Workouts**, each with its minutes, average heart rate, distance and elevation. Workouts you've already imported are left unticked.

Only these are read, on your device; the rest of your health data isn't kept or sent anywhere. Importing a newer export later only adds what's new. For treadmill workouts, type the incline you used: the watch doesn't record it, and it changes the calories a lot. Older exports without a workout's average heart rate get it from the watch's heart-rate readings during the workout. If you imported Apple's daily active energy from Cronometer, you can remove it on those days so nothing counts twice.

How the calories are worked out: walks and runs use the ACSM equations from your pace (distance over time) and the climb; other cardio uses your average heart rate (Keytel); lifting uses the activity's average for its effort, because heart rate climbs from straining and reads high. All of them count only the calories on top of resting, since your daily target already includes those. Tap the workout in your diary to see every estimate, including Apple's, and pick another.

## Moving your meals from A Better Ledger

Recipes, calories and protein, and the week plan used to live on A Better Ledger's Groceries page. The shopping list, prices and grocery budget stay in the Ledger; the meals now live here, next to your diary.

1. In A Better Ledger, download a backup (**Data**), or a plan file (**Groceries → Import / export → Download plan**).
2. Here, open **More → Meal plan → Import from A Better Ledger** (or **Settings → Import**) and choose that file (unzip a .zip backup first).

Each meal comes over with its ingredients, steps, calories, protein, times a month and any swaps. Importing again updates the same meals instead of adding copies. Add carbs and fat to a meal (tap it, then **Edit**) so logging it counts every macro.

## Moving your workouts from A Better Life Tracker

The workout plan and lifting log used to live in A Better Life Tracker. Your lifting time blocks stay there, so your schedule doesn't change; the plan and log now live here, next to your food and weight.

1. In A Better Life Tracker, go to **Settings → Download backup**.
2. Here, open **More → Lifting → Import from Life Tracker** (or **Settings → Import**) and choose that file.

Workout A and B come over with their exercises, notes and weights, along with every logged session. Importing again adds only sessions that aren't here yet.

## Opening the file on your devices

**Easiest: the web link.** Open **[seanwithanai.github.io/A-Better-Health-Tracker](https://seanwithanai.github.io/A-Better-Health-Tracker/)** on any phone, tablet or computer. It's this same app, served by GitHub, and it always has the newest version. Your data is saved in that browser on that device, just like the downloaded file. There's no account and no tracking. Live barcode scanning works here. On iPhone or iPad, open it in Safari, tap **Share** (on iOS 26 and later, tap **•••** first), then **Add to Home Screen** to keep it like an app. **Do this on iPhone and iPad:** Safari can erase a website's saved data if you go 7 days of using Safari without opening it, but it keeps the data of pages added to the Home Screen. The app reminds you once. On Android, use Chrome's **⋮ → Add to Home screen**.

Prefer to keep your own copy of the file? Download `A-Better-Health-Tracker-<date>.html`: open it in the file list above, then use the **Download raw file** button (↓) at the top right of the file view.

**Desktop (Windows, macOS, Linux)**
1. Download the file and move it somewhere permanent, like Documents.
2. Double-click it. It opens in your default browser (Chrome, Edge, Firefox, Safari and Brave all work).
3. Always open it the same way: same file, same place, same browser. Your data is saved in that browser for that file.

**iPhone and iPad**
**Because of iOS, an HTML file saved on your iPhone or iPad can't be opened in Safari.** Use the web link above, or **PageVault**: open the app's PageVault link in Safari, tap **Share**, then **Add to Home Screen**. Your data is then saved on your server and syncs with your other devices.

**Android**
1. Download the file in Chrome.
2. Open it from Chrome: **⋮ → Downloads** and tap the file.
3. Turn on backups (the app reminds you every 7 days), or use the web link or **PageVault** instead.

**Moving to another device:** download a backup in the app, open the app on the new device, and restore the backup there. With PageVault there's nothing to move.

## Where your data is stored

| Opened from… | Saved to | Badge shown under the app's name |
|---|---|---|
| **PageVault** | Your own server only, separately for each signed-in person. Nothing is kept in the browser. No backup reminders. | *Saved to your server* |
| **A local file or the web link** | This browser only. The app asks the browser to keep its data rather than clear it to free up space. Use **Settings → Back up** to keep a copy; a reminder appears after 7 days without one. | *Saved on this device only* |

Each year of your diary is saved separately, so years of logging stay quick to save. Backups include your diary, foods, recipes, meal plan, weights, workout plan and lifting log, targets and settings, including any API keys.

**In PageVault**, barcode and food lookups go through your server first, so they work in browsers that block an app's own requests there (Brave on iPhone). That needs PageVault 2026-11-30 mk1 or newer (mk2 or newer for supplements); on older versions the app asks the databases directly. PageVault over plain http can't use the live camera (browsers only allow it on secure pages), so scanning there takes a photo instead.

## Versioning

Only the newest release is kept in the repo: `A-Better-Health-Tracker-2026-12-26.html`. Each new release replaces it, and `docs/index.html` (what the web link opens) is updated to match. Your data isn't stored in the file, so moving to a new release keeps it.

Releases are named with their date. The first release of a day is just the date; later releases that same day add `mk1`, `mk2`, `mk3`… (the count starts over each day). The version is also shown inside the app.

### Changelog

| Version | Notes |
|---|---|
| **2026-12-26** | **Ask AI about your data.** A new **Ask AI** button turns a question and a short summary of your data into text for any AI chat, with example questions to start from. Your name, exact age, exact weight, notes and brand names stay out, and recipes you named become codes like "Recipe A". You choose what to share and see the exact text before you copy it. |
| **2026-12-21** | **Meal plan in the diary, and planned meals that recalculate.** Under **Add food**, a new **Meal plan** tab lists today's planned meals for that meal first, then the rest of your plan; tap one to log it. A planned meal with ingredients that aren't all linked to foods now opens a sheet before you log it: change any amount and the calories and macros update. Linked foods count exactly; other ingredients are **estimated** from typical values (tap **kcal** to type your own, **Link** to match a food, or **+ Add as text**, like "6 oz pork loin"). Before, a meal that mixed linked foods with text lines kept its typed calories and never changed when you changed an amount. The recipe and the meal list show the same estimate. |
| **2026-12-19 mk1** | **Hermes as an AI chat.** Snap meal, label reading and the copy buttons can now use **Hermes**: pick it when the app asks which AI you use (or in **Settings → AI → Change**). It opens Nous Chat, or the web address of your own Hermes if you add one. |
| **2026-12-19** | **AI meals and quick adds in Recent and search.** Foods from Snap with AI, quick adds and imported Cronometer meals now show in **Recent** and in search once you've logged them, even if you didn't save them to My foods, so you can log them again in a tap. The same item logged on several days shows once. **Recent** is now in the order you last ate things. Foods you hide or delete yourself stay out. |
| **2026-12-08** | **Import from Apple Health.** A proper Apple Health import, in **More**, **Settings**, the **Weight** page and **+ → Exercise**: a short how-to, then one screen to bring in weigh-ins with body fat and waist (the first reading of each day), water, your height and age (when they differ from your settings) and Apple Watch workouts, for the last 30 or 90 days, the year, or everything. It never overwrites what you logged yourself: days with a weigh-in only get a missing body fat or waist, and days with water are left alone. The whole export is read in one pass, on your device. |
| **2026-12-05** | **Swap ingredients when you log a planned meal.** Link a meal's ingredients to real foods (each text line has a **Link** button that searches for it and starts at the amount it lists), and the meal's nutrition comes from them, every nutrient. Under each diary meal, tap a planned meal to log it, or ✎ to change it first: **Swap** an ingredient for what you used, change an amount, add or remove one, and log it for that time only or make it part of the meal. Until every ingredient is linked, the numbers typed on the meal are used. Also: **Settings → Quick-add under each meal** can show what you had the day before instead of the meal plan. |
| **2026-12-04 mk1** | **Lifting log and watch workouts work together.** Logging Workout A or B on a day that already has a lifting workout imported from your Apple Watch now turns that entry into the session (with the watch's minutes and heart rate) instead of adding a second one, so its calories count once. |
| **2026-12-04** | **Apple Watch workouts.** **+ → Exercise → Import from Apple Watch** reads the Health app's export (export.zip or export.xml) on your device and lists your workouts with their minutes, average heart rate, distance and elevation. Calories come from those measurements, not from Apple: pace and climb for walks and runs, heart rate for other cardio, the activity's average for lifting. Apple's number is kept on the entry to compare. Type a treadmill's incline right in the list. A workout already in your diary (logged by hand or from the lifting log) gets the watch's minutes and heart rate instead of a duplicate, and re-importing skips what's already in. Optionally removes the Apple Health active energy entries from a Cronometer import on those days. |
| **2026-12-01 mk1** | **Meal plan.** A new **Meal plan** page (More → Meal plan on phones, a tab on computers): your meals with their recipe, ingredients, calories, protein, carbs, fat and fiber, and how many times a month you have each. **This week** spreads them across the days, marks prep days, shows the day's calories and protein against your targets, and lets you swap a day's meal. The planned meals also show under each meal in the diary: tap one to log it. Each meal gets a food of its own, so it can be searched and its numbers stay in step when you edit the meal. Imports meals from an A Better Ledger backup or grocery plan file, whose shopping list and budget stay in the Ledger. |
| **2026-12-01** | **Now A Better Health Tracker, with a lifting log.** Renamed from A Better Food Tracker; your data carries over as it is. New **Lifting** page (More → Lifting on phones, a tab on computers, and Lifting in the **+** menu): a Workout A and B plan you can edit, logging the weight and reps for each set with last time's numbers shown, progress graded exercise by exercise with what to try next, a history of sessions, and run notes and tips. Logging a workout adds its calories to the day's exercise (and editing or deleting it updates them). **Copy for AI** includes your plan, the last 8 weeks of lifts, and your recent calories, protein and weight. Import the plan and log from an A Better Life Tracker backup. |
| **2026-11-30 mk8** | **New, modern look.** On phones, a bottom tab bar (Diary, Trends, Weight, More) with a center **+** that opens one menu for food, barcode, snap meal, quick add, water, exercise, weight and notes; My foods, Targets and Settings sit under More. The diary has a week strip (dots on logged days, arrows move a week), an energy summary with Consumed, Burned and Remaining rings plus energy and macro bars, cleaner meal cards and section headings. Pop-ups slide up from the bottom with rounded corners. The weight trend line no longer stretches across months without weigh-ins. On wide screens the diary and nutrients sit side by side without overflowing. |
| **2026-11-30 mk7** | **Any AI.** Snap meal, label reading and the copy-for-coaching buttons now work with any AI chat: the app asks which you use (ChatGPT, Gemini, Copilot or another one, with its web address) and opens it. Automatic mode takes an OpenAI, Google (Gemini) or Anthropic API key, with the model changeable. Replies are read more flexibly (like "Protein (g)" or "Calories"). **Edit numbers** on each item before adding it. **Recipes** can have their per-serving numbers typed in, replacing the ingredient totals, or be saved with no ingredients at all. Earlier AI settings carry over. |
| **2026-11-30 mk6** | **Supplements.** Barcodes and search now also look in the NIH Dietary Supplement Label Database, so multivitamins, probiotics and other supplements come in with their Supplement Facts: every vitamin and mineral counts toward your targets (IU converted, folic acid counted as folate), and anything else on the label (biotin, iodine, probiotic strains) is listed under "Also contains". Supplements show their serving, like "2 gummies". When a barcode is known by name but has no nutrition facts anywhere, the name and brand are kept and you can snap the label. **Read the label with AI** now reads Supplement Facts too. |
| **2026-11-30 mk5** | **Macros in color too.** On the diary, the calories number and the protein, carbs, fat and fiber amounts turn yellow, orange or red text as they near or pass their targets (green when protein or fiber is reached), with a percent badge next to each and a short note under the bar ("38 g left", "64 g over · stop"). Net carbs moved under the carbs bar. Colored text uses darker shades so it stays readable in Day and Dark. |
| **2026-11-30 mk4** | **Easier-to-read nutrients and warning colors.** Nutrient rows are larger, with the amount against your target, a percent badge, and what's left or how far over you are; two columns on wider screens, and rows without a target show just the amount. Calories, carbs, fat and limits turn yellow at 50%, orange at 75% and red at 100% with "stop for today" (on the diary's calories and macro bars too); protein, fiber and vitamins turn green when reached. Settings has **Warning colors** (calories, carbs, fat & limits, all nutrients, or off) and the three percentages. Every color also has words and an icon. |
| **2026-11-30 mk3** | **More accurate goal dates and trend.** When you set your own calories, the goal date now uses the rate those calories actually give against your maintenance, instead of your chosen goal rate. A weigh-in after more than 2 weeks without one starts the trend over, so an old reading (like last year's body scan) no longer drags it, and the 7- and 30-day changes only show when you weighed in around then. **Cronometer import** now works with the basic export, where foods are listed without nutrients: each meal comes in with its exact totals from Daily Nutrition. Water logged as food goes on the water tracker, and importing again doesn't double it. |
| **2026-11-30 mk2** | **Workouts and lifting.** Exercise is now Lifting, Circuit training, Treadmill, Running, Walking, Hiking, Cycling, Stationary bike, Elliptical, Rowing, Swimming, HIIT, Sports, Yoga and Other. Enter minutes plus any of average heart rate, speed and incline, distance, how hard it felt, or your watch's calories, and every estimate shows side by side with the most accurate one recommended (pace and incline, then heart rate for cardio; effort for lifting, since heart rate reads high there). You can pick another or type your own. Estimates count only calories above resting, so they aren't counted twice with your daily target. Log lifts with sets, reps and weight, see total volume, and save workouts for one-tap logging that remember your latest weights. Workouts and lifts are included in **Copy day**. |
| **2026-11-30 mk1** | **Lose, maintain or gain.** Pick a goal and your macros balance themselves: more protein in a deficit (2 g per kg, based on your goal weight), moderate at maintenance, more carbs in a surplus, with **High protein**, **Lower carb**, **Keto** and **Custom** plans. **When you'll reach your goal:** a goal card on the Weight tab with the date at your planned rate and at your actual pace, progress so far, and a chart that projects both to your goal; the date also shows on the diary and Targets. **More accurate targets:** based on your smoothed trend weight; Katch-McArdle when you log body fat %; learns your real maintenance from your logs and weigh-ins after 2 weeks (skipping days that weren't fully logged, without counting exercise twice, and moving at most 25% from the formula); a best-fit weekly rate instead of comparing two days; protein for higher body weights based on an adjusted weight; warnings for very fast rates, targets under safe minimums and a goal weight on the wrong side. Food you add goes to the likelier meal for the time of day (snacks mid-afternoon). Water defaults to 80 fl oz in 8 fl oz glasses. |
| **2026-11-30** | First release: diary with meals, nutrient targets for 38 nutrients, barcode scanning (live or from a photo), USDA and Open Food Facts search, meals from a photo with AI (copy & paste, or automatic with an API key), custom foods, recipes, quick add, water, exercise, weight trend, trends, Cronometer import, backup and CSV export. |

## Credits

Food data from [USDA FoodData Central](https://fdc.nal.usda.gov) (public domain) and [Open Food Facts](https://world.openfoodfacts.org) (Open Database License). Nutrient targets from the US Dietary Reference Intakes. Not medical advice.

## License

[MIT](LICENSE): free to use, change and share, including in your own projects. Keep the copyright notice.

<div align="center"><sub>A Better Health Tracker · Food, Nutrition, Weight & Workouts · by SeanwithanAI</sub></div>
