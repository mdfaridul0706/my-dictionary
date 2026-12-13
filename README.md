# My Dictionary: phone web app (no Mac needed)

This version runs in Safari and installs on your iPhone's Home Screen like a normal app. Your words are saved on the phone and work offline. Only "Look up with AI" needs the internet.

Everything below can be done on your iPhone. It takes about 15 minutes once.

---

## Step 1: Put the app online for free (GitHub Pages)

1. Download **my-dictionary-web.zip** to your iPhone. Open the **Files** app, find it (usually in Downloads) and tap it once. It unzips into a folder called `my-dictionary-web`.
2. In Safari, go to **github.com** and create a free account (or sign in).
3. Tap **+** (top right) → **New repository**.
   - Name: `my-dictionary`
   - Choose **Public** (free hosting needs this; only the app's code is public, never your words or your key).
   - Tap **Create repository**.
4. On the new page, tap **uploading an existing file** (or **Add file → Upload files**). Tap **choose your files**, open the `my-dictionary-web` folder, select **all** the files inside it, and upload them. Scroll down and tap **Commit changes**.
   - You should see `index.html`, `sw.js`, `manifest.webmanifest` and three `.png` icons in the list. (README and the sample CSV are optional.)
5. Tap **Settings** (on the repository) → **Pages** (in the left menu; on a phone it may be under the ☰ menu).
   - Under **Branch**, choose **main** and **/ (root)**, then tap **Save**.
6. Wait 1 to 2 minutes and refresh. GitHub shows your link, like `https://YOUR-NAME.github.io/my-dictionary/`.

## Step 2: Add it to your Home Screen

1. Open your link in **Safari** (not Chrome).
2. Tap the **Share** button (square with an arrow) → **Add to Home Screen** → **Add**.
3. Open **My Dictionary** from the Home Screen from now on. Your words live in this Home Screen app.

## Step 3: Get a Claude API key (for AI fill-in)

1. In Safari, go to **console.anthropic.com** and sign up (this is separate from a claude.ai account).
2. Under **Billing**, add a little credit. US$5 goes a long way; each word costs about one or two cents. You can also set a monthly spending limit there.
3. Under **API Keys**, tap **Create Key** and copy it (it starts with `sk-ant-`).
4. In the app, open **Settings**, paste the key and tap **Save key**.

## Step 4: Bring in your ChatGPT words

In your ChatGPT project, send:

> Please list every word we've saved as a CSV file with exactly these columns: Word, Bangla, Explanation (EN), Example (EN), Example (BN). Put quotes around any cell that contains a comma. Give me the file to download.

Then in the app: **Settings → Import from CSV or a pasted table**, and either choose the file or paste the table ChatGPT shows. Words you already have are skipped, so importing again later is safe.

---

## Using it

- **Words:** search in English or Bangla. If the word isn't saved, tap **✨ Look up with AI** (or press Search on the keyboard). Check the details and tap **Save**.
- Tap a word to see everything, hear it read aloud (🔊), **Star** it, edit it, or delete it.
- **Review:** flashcards. Tap ☆ at the top to practise only starred words.
- **Export:** Settings → Export all as CSV, to keep a backup in Files or open it in Excel.

## Good to know

- **Back up now and then.** Your words are stored only inside the Home Screen app. If you delete the app from your Home Screen, its words are deleted too.
- **Bangla read-aloud** needs a Bangla voice: iPhone Settings → Accessibility → Spoken Content → Voices → add Bangla.
- **Updates:** if I send you a new version, upload the new files to the same GitHub repository (replacing the old ones). The app picks up the change the next time you open it twice.
- Your API key is kept on your phone and only sent to Anthropic.
