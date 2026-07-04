---

## ⚙️ How It Works

Each message goes through the same five-step pipeline:

1. **Emotion detection** — lexicon match across EN/HI/TA keywords → one of `confused` / `excited` / `anxious` / `sad` / `neutral`
2. **TF-IDF retrieval** — the message is tokenized and scored against a 22-entry knowledge base (streams, exams, scholarships, ITI/diploma, skill schemes, entrepreneurship schemes) via cosine similarity; the top 3 chunks are pulled in as RAG context
3. **Profile extraction** — a low-temperature Groq call extracts `{name, grade, stream, gender, interests, career_goal}` as JSON and merges it into the running profile (never overwrites a known value with `null`)
4. **Prompt construction** — RAG context + emotion tone + selected language + live profile are combined into one system prompt
5. **Main chat call** — Groq responds in a fixed `📌 / ✅ / 📚 / 💡 / 🔗` format, which the frontend parses into styled cards instead of raw text

The UI (profile panel, mood badge, session stats) updates after every turn.

---

## 🎨 Customizing

| Want to change... | Edit... |
|---|---|
| Knowledge base content | The `KNOWLEDGE_BASE` array in `index.html` — add streams, exams, or schemes; no other code needs to change |
| Languages | `UI_TEXT` object for strings, plus add a matching option in the `.lang-pills` markup |
| Colors / branding | CSS custom properties in `:root` at the top of the `<style>` block |

---

## 🗺️ Roadmap

- [ ] Backend proxy for the Groq API key (production-safe deployment)
- [ ] Persistent chat history across sessions
- [ ] Expand knowledge base beyond streams/exams/scholarships
- [ ] Voice input support

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome — feel free to check the [issues page](https://github.com/kokilamariyayi/vidyapath/issues).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Kokila M**
Final-year B.Tech AI & Data Science student | Building in public

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/kokila-m-ai-ds/)
[![Email](https://img.shields.io/badge/Email-Contact-red?logo=gmail&logoColor=white)](mailto:kokilakoki3376@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/kokilamariyayi)

<div align="center">

⭐ **Star this repo if it helped you!**

</div>
