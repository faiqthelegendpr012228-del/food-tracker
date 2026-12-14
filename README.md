# Plateful

A calorie and macro tracker for your phone. Snap a photo of your food and Claude works out what is on the plate, how much, and the calories, protein, carbs and fat. It logs it against your daily goals.

## What it does

- **Scan food:** take a photo of a meal. Claude lists each food with its amount and calories.
- **Food label:** photo of a nutrition table. Claude reads the numbers for one serving.
- **Barcode:** photo of the barcode, or type the number. It is looked up in Open Food Facts. If the phone can't read it or it isn't found, Claude identifies the pack from the photo.
- **Describe it:** type "chicken shawarma and a Coke" and Claude estimates it.
- **Manual entry**, and **Log again** for foods you eat often.
- **Fix results:** say what's wrong ("2 eggs, not 3, no butter") and Claude corrects it. You can also edit any item, add items, change servings, the time or the day.
- **Today:** calories left on the plate, protein, carbs and fat rings, the week strip, a streak, and the meals list.
- **Water:** a daily water goal worked out from your weight (about 35 ml per kg), plus more if you train and if you live somewhere hot. Log a glass (250 ml), 500 ml or any amount from the Today screen. You can set your own goal in Profile.
- **Progress:** calories for the last 14 days against your goal, 7-day averages, and a weight chart.
- **Profile:** works out your calorie and macro goals from age, height, weight, activity and goal (Mifflin-St Jeor). You can type your own numbers instead.

It knows Pakistani home cooking: each roti, chapati, paratha or naan is counted as its own item, the salan is named (karahi, aloo gosht, daal…), and it assumes home-style oil or ghee unless the salan looks dry.

Photo estimates are a best guess and are often 10 to 30% off, mostly on portion size.

## Two ways to use it

**Inside Claude (the artifact link):** photos are read by Claude with no API key. Your log is saved to your Claude account.

**From GitHub Pages:** open **https://faiqthelegendpr012228-del.github.io/food-tracker/**. In Safari, tap Share, then **Add to Home Screen**. The log is saved on the phone, so use **Copy backup** now and then. In **Profile → Photo analysis**, choose who reads your photos:

- **Gemini (free key):** get a key at aistudio.google.com (Get API key → Create API key) and paste it in. **Automatic** asks Google which models the key can use and picks the newest Flash model; if one is over its free limit, it tries the next. On the free tier Google may use what you send to improve its products and people at Google may read it, so keep faces and private things out of photos. Free limits change without notice and reset at midnight Pacific time. Don't turn on billing for that Google project.
- **Claude (paid key):** paste an Anthropic API key from console.anthropic.com. Each photo costs about 2 to 3 cents on Claude Opus 5.5, less on Sonnet or Haiku.

Keys are kept only on the phone and are sent only to Google or Anthropic.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `vendor/anthropic.mjs` | Anthropic's official JavaScript SDK (`@anthropic-ai/sdk` 1.20.0), bundled into one file, used only on GitHub Pages |
| `vendor/genai.mjs` | Google's official Gemini JavaScript SDK (`@google/genai` 3.9.0), bundled into one file, used only on GitHub Pages |
| `sw.js` | Offline support |
| `manifest.webmanifest`, `icon-*.png` | Home Screen name and icon |

## Updating

After changing a file, change `CACHE` in `sw.js` (for example `plateful-v5`). Phones then get the new copy the next time they open the app online.
