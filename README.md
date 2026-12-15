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
   - You should see `index.html`, `sw.js`, `firebase.js`, `manifest.webmanifest` and three `.png` icons in the list. (README and the sample CSV are optional.)
5. Tap **Settings** (on the repository) → **Pages** (in the left menu; on a phone it may be under the ☰ menu).
   - Under **Branch**, choose **main** and **/ (root)**, then tap **Save**.
6. Wait 1 to 2 minutes and refresh. GitHub shows your link, like `https://YOUR-NAME.github.io/my-dictionary/`.

## Step 2: Add it to your Home Screen

1. Open your link in **Safari** (not Chrome).
2. Tap the **Share** button (square with an arrow) → **Add to Home Screen** → **Add**.
3. Open **My Dictionary** from the Home Screen from now on. Your words live in this Home Screen app.

## Step 3: Get an OpenAI API key (for AI fill-in)

The app uses OpenAI (the company behind ChatGPT) by default. Note that a ChatGPT Plus subscription does not include API use; the API is billed separately, pay as you go.

1. In Safari or on your computer, go to **platform.openai.com** and sign in with the same account you use for ChatGPT.
2. Open **Settings → Billing** and add a little credit. US$5 goes a long way; each word costs well under one cent. You can set a monthly limit there too.
3. Open **API keys** (platform.openai.com/api-keys), tap **Create new secret key**, give it a name such as `my-dictionary`, and copy it. It starts with `sk-`. You can only see it once, so paste it straight into the app.
4. In the app, open **Settings**, make sure **OpenAI (ChatGPT)** is selected, paste the key and tap **Save key**.

Each device needs the key once (it isn't synced, for safety).

**Prefer Claude?** Tap **Claude** in Settings and paste a key from console.anthropic.com instead. You can switch back any time; each key is remembered separately.

## Step 4: Bring in your ChatGPT words

In your ChatGPT project, send:

> Please list every word we've saved as a CSV file with exactly these columns: Word, Bangla, Explanation (EN), Example (EN), Example (BN). Put quotes around any cell that contains a comma. Give me the file to download.

Then in the app: **Settings → Import from CSV or a pasted table**, and either choose the file or paste the table ChatGPT shows. Words you already have are skipped, so importing again later is safe.

---

---

## Optional: sync your words between phone and computer (free, Firebase)

Do this once, on your computer (it's easier on a big screen). It takes about 10 minutes. Firebase is Google's free database service; the free plan needs no credit card and is far more than enough for a dictionary.

**1. Create the project**
1. Go to **console.firebase.google.com** and sign in with a Google account.
2. Click **Create a project** (or **Add project**). Name it `my-dictionary`. Turn **off** Google Analytics. Click **Create project**, then **Continue**.

**2. Turn on email sign-in**
1. In the left menu open **Build → Authentication**, click **Get started**.
2. Under **Sign-in method**, click **Email/Password**, switch **Enable** on (leave "Email link" off), and click **Save**.

**3. Create the database**
1. In the left menu open **Build → Firestore Database**, click **Create database**.
2. If asked for an edition, keep **Standard**. Pick the location **australia-southeast1 (Sydney)**. Choose **Start in production mode**, then **Create**.
3. Open the **Rules** tab, delete everything in the box, paste the rules below, and click **Publish**. They make sure only you can read and change your words.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

**4. Get your setup code**
1. Click the gear next to **Project Overview** → **Project settings**.
2. Under **Your apps**, click the web icon **</>**. Give it the nickname `my-dictionary`, leave "Firebase Hosting" unticked, and click **Register app**.
3. Firebase shows some code. Copy the part that starts with `const firebaseConfig = {` and ends with `};`. That's your setup code. It isn't secret, so it's fine to email it to yourself to get it onto your phone.

**5. Connect each device**
1. Open My Dictionary → **Settings → Sync between devices**.
2. Paste the setup code and tap **Save setup code**.
3. On the first device, type an email and a password and tap **Create account**. On every other device, use the same email and password and tap **Sign in**.

Words already on each device are merged (no duplicates), and from then on any change on one device appears on the others within seconds. Each device still keeps its own copy, so the app works offline and catches up when it's back online.

---

## Using it

- **Words:** search in English or Bangla. If the word isn't saved, tap **✨ Look up with AI** (or press Search on the keyboard). Check the details and tap **Save**.
- In **A to Z** order, words are grouped under letter headings that stay at the top while you scroll. Tap or slide along the **A–Z strip** on the right edge to jump to a letter.
- **Word of the day** sits at the top of the list. Try to remember the meaning, then tap to check.
- Each word shows its level: **New**, **Learning** or **Known**. Tap **Still learning** to see only the words you haven't mastered.
- **Word page:** tap a word to see everything, hear it read aloud (🔊), see how well you know it, and add similar and opposite words plus a memory tip with AI. Write your own sentence with the word and AI tells you if it is right. You can **Star** it, **Mark as tricky**, edit it, or delete it.
- **Learn:** set a daily goal (Settings), then tap **Start today's review**. Flashcards come back just before you'd forget them: tap Forgot, Hard, Good or Easy. Words you forget come back again in the same session.
- **Quizzes** (in Learn): Bangla → English, English → Bangla, fill the gap, and a tricky-words mix. Your streak, goal ring and 7-day chart show your progress.
- **Export:** Settings → Export all as CSV, to keep a backup in Files or open it in Excel. The backup includes similar words, opposite words and memory tips.

## Good to know

- **Back up now and then** if you don't use sync. Without sync, your words are stored only inside the Home Screen app, and deleting the app from your Home Screen deletes them too.
- **Bangla read-aloud** needs a Bangla voice: iPhone Settings → Accessibility → Spoken Content → Voices → add Bangla.
- **Updates:** if I send you a new version, upload the new files to the same GitHub repository (replacing the old ones). The app picks up the change the next time you open it twice.
- Your API key is kept on your phone and only sent to the AI provider you chose (OpenAI or Anthropic).
