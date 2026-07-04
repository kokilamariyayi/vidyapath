# VidyaPath — Multilingual AI Career Guidance Chatbot

A single-file (`index.html`) AI career guidance assistant for Indian Class 8–12
students, built with vanilla JS, a hand-rolled TF-IDF RAG pipeline, lexicon-based
emotion detection, and the Groq API for LLM inference.

## Tech stack

| Layer | Implementation |
|---|---|
| LLM inference | Groq API, `llama-3.1-8b-instant` (LPU hardware) |
| RAG | TF-IDF vectorization + cosine similarity, pure JS, no libraries |
| Profile extraction | Secondary Groq call, structured JSON slot filling |
| Emotion detection | Lexicon-based classifier — 5 states, EN/HI/TA keywords |
| Multilingual | LLM-native translation via prompt engineering (no translation API) |
| Frontend | Vanilla JS + CSS3, zero framework, zero build step |
| Hosting | Firebase Hosting (static CDN) |

## 1. Add your Groq API key

Open `index.html`, find this line near the top of the `<script>` block:

```js
const GROQ_API_KEY = "your-groq-key-here";
```

Replace it with a real key from [console.groq.com](https://console.groq.com/keys).

> ⚠️ **Security note:** this calls the Groq API directly from the browser, so the
> key is visible in page source to anyone who opens dev tools. That's fine for a
> personal demo / portfolio project, but **do not** ship this pattern to real
> users — proxy the call through a small backend (Cloud Function, Node server,
> etc.) so the key stays server-side before you put this in front of the public.

## 2. Run it locally

No build step needed. Just open the file, or serve it:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080` (or whatever port you're given).

## 3. Deploy to Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # choose "Use an existing project" and pick this folder as public dir
firebase deploy
```

`firebase.json` is already set up to serve `index.html` as the single entry point.

## Project structure

```
vidyapath/
├── index.html      # entire app — markup, styles, and JS in one file
├── firebase.json    # Firebase Hosting config
└── README.md        # this file
```

## How it works (per message)

1. **Emotion detection** — lexicon match across EN/HI/TA keywords → one of
   confused / excited / anxious / sad / neutral.
2. **TF-IDF retrieval** — the message is tokenized and scored against a
   22-entry knowledge base (streams, exams, scholarships, ITI/diploma,
   skill schemes, entrepreneurship schemes) via cosine similarity; top 3
   chunks are pulled in as RAG context.
3. **Profile extraction** — a low-temperature Groq call extracts
   `{name, grade, stream, gender, interests, career_goal}` as JSON and merges
   it into the running profile (never overwrites a known value with null).
4. **Prompt construction** — RAG context + emotion tone + selected language +
   live profile are combined into one system prompt.
5. **Main chat call** — Groq responds in the fixed 📌/✅/📚/💡/🔗 format, which
   the frontend parses into styled cards instead of raw text.
6. **UI updates** — profile panel, mood badge, and session stats (message
   count + topics covered) update after every turn.

## Customizing

- **Knowledge base:** edit the `KNOWLEDGE_BASE` array in `index.html` to add
  more streams, exams, or schemes — no other code needs to change.
- **Languages:** UI strings live in `UI_TEXT`; add a new language key there
  and a matching option in the `.lang-pills` markup.
- **Colors/branding:** all design tokens are CSS custom properties in `:root`
  at the top of the `<style>` block.
