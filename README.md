# Teller – calorie & nutrition tracker

A web app for iPhone. Search German groceries (live data from Open Food Facts),
log what you eat, and track calories, protein, carbs, fat, sugar, fiber and salt.

## Files
- `index.html` – the whole app
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png` – Home Screen name and icon
- `sw.js` – lets the app open even without internet (searching still needs internet)

## Put it online (free) – GitHub Pages
1. Create a free account at github.com.
2. Click **New repository**, name it `teller`, set it to **Public**, and create it.
3. Click **uploading an existing file** and drag in all the files from this folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch", choose `main` and `/ (root)`, then click **Save**.
5. After about a minute, your app is at `https://<your-username>.github.io/teller/`.

(Alternative: drag this folder onto app.netlify.com/drop.)

## Install on your iPhone
1. Open the link in **Safari** (not Chrome).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Always open Teller from the Home Screen icon. It runs full screen, like a normal app.

## Smart suggestions for custom foods (optional)
When you create a custom food, tap **Suggest values**:
- Without a key, it averages similar products from Open Food Facts (free).
- With a Claude API key, Claude also reads your description, e.g. a list of ingredients
  with amounts, and calculates the values. It costs a few cents per suggestion, billed to your Anthropic account.

To get a key: sign in at platform.claude.com, add some credit under **Billing**,
then create a key under **API keys**. Setting a monthly spend limit is a good idea.
In Teller, paste the key under **Settings → Smart suggestions**. The key is stored only on your phone.

## Good to know
- Your log is saved only on your phone. Use **Settings → Backup** now and then.
- Values come from a community database. If a number looks wrong, check the package
  and save the product as a custom food.
- To update the app, upload the changed files to GitHub again.
