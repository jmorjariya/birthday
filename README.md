# Birthday card

Six small puzzles, a cake with candles and a bouquet. You type two names, and the card uses them everywhere. No real name is saved in this file.

| File | What it is |
|---|---|
| `index.html` | The card |
| `README.md` | This guide, only for you |

## 1. Try it

1. Double-click `index.html`. It opens in your browser.
2. Write her name on the letter and your name on the envelope. Each name can have up to 20 letters. Hindi and Gujarati work too.
3. Press **Open the card** to see what she will see.
4. Press the browser's Back button to return to the names.

## 2. Send it to her

A link is the best way. It works on Android and iPhone, and she can blow out the candles using the mic.

### Way A: send a link (best)

First, put the card online. You do this only once, and GitHub Pages is free.

1. Sign in to [github.com](https://github.com) and create a **New** repository. Name it `birthday-card` and choose **Public** (free GitHub Pages needs a public one).
2. Press **uploading an existing file**, drop in `index.html`, then press **Commit changes**.
3. Open **Settings**, then **Pages**. Under **Branch**, choose `main` and `/ (root)`, then press **Save**.
4. Wait a minute or two and reload that page. It shows your address:

   `https://YOUR-USERNAME.github.io/birthday-card/`

Now make her link.

1. Open your address on your phone and write both names.
2. Tap **Send link** and choose WhatsApp. On a computer the button says **Copy link**, so paste it into the chat.

Her link looks like this:

`https://YOUR-USERNAME.github.io/birthday-card/?to=HER-NAME&from=YOUR-NAME`

It opens on the first puzzle, so she never sees the page where you typed the names. The names are only in her link, not in your public GitHub files.

### Way B: send a file (nothing to put online)

1. Open `index.html` on your computer and write both names.
2. Press **Save card file**. A file like `For-HERNAME.html` goes to your Downloads folder.
3. Send that file in WhatsApp as a **Document**, or by email.

Know this first:

- Send the saved file, not `index.html`. The plain one would ask her for the names.
- On Android, she must open it with Chrome.
- On iPhone, the puzzles usually don't run from a file. Send a link instead.
- The mic may not work from a file. She can tap the candles.

## 3. Check before you send

- Open her link in a private (incognito) window and check the spelling of both names.
- To skip the puzzles and check the ending, add `#cake` to the end of the link. Don't send her that version.

## 4. Change the words

Open `index.html` in a text editor and search for `EDIT THESE`.

| In the code | What it changes |
|---|---|
| `QUESTION` | The question after the last puzzle |
| `WISH` | The birthday message above the bouquet |
| `LINES` and `LAST` | The secrets behind the flowers, and the final one |
| `PAGES` | The title, rule and win message of each puzzle |
| `TEASE` | The jokes when a drawing gets stuck |
| `RUN` and `QN` | The words on the No button, and the line above it |
| `BLOW` | How hard she must blow. Lower is easier |
| `<title>` near the top | The title a chat app may show with your link |

Use `${NAME}` for her name and `${FROM}` for yours. They work only inside backticks:

```js
const WISH=`Happy birthday, ${NAME}`;   // works
const WISH="Happy birthday, ${NAME}";   // shows ${NAME} as plain text
```

### If you want fixed names again

Fill in these two lines at the top of the script:

```js
const TO_NAME='';
const FROM_NAME='';
```

The card then opens straight away and never asks for names. If you upload that version to GitHub, the names are public.

## 5. If something goes wrong

| Problem | What to do |
|---|---|
| She sees "Write both names" | She got the plain address. Send her the link from the button. |
| The page says 404 | Wait a few minutes after uploading. Check that the file is named exactly `index.html`. |
| A name is spelled wrong | Type the names again and send the new link. |
| There is no music | Turn up the volume. On iPhone, turn off silent mode. |
| The mic doesn't hear her | Allow the mic and blow close to it, or tap the flames. |
| Your new words don't show | Upload `index.html` again, wait up to 10 minutes, then reload. |
