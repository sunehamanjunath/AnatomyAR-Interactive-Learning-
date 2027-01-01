# 🫀 AnatomyAR - Interactive Anatomy Learning in 3D & AR

**Learn anatomy by exploring it, not just reading about it.** AnatomyAR turns a phone or laptop into an anatomy lab: scan a card and a real 3D organ appears in the room, tap its parts to learn them, listen to explanations, and test yourself with quizzes - all in the browser, no app install needed.

🔗 **Live demo:** 
click on this link for the final website:  https://sunehamanjunath.github.io/AnatomyAR-Interactive-Learning-/

> 💡 Open the live link on your **phone** to try the AR features (camera access works over HTTPS on GitHub Pages).

---

## ✨ Features

| Feature | What it does |
|---|---|
| 📷 **AR Scanner** | Point your camera at a printed/on-screen marker card and the matching 3D organ appears anchored in real space. |
| 🧩 **Interactive 3D study pages** | Rotate, zoom and explore each organ. Numbered hotspots label its parts and explain their functions. |
| 🔊 **Voice narration & guided tour** | A built-in narrator reads explanations aloud, and a guided tour walks through every part automatically. |
| 🤖 **AI assistant** | Ask anatomy questions in a chat widget (works offline with a built-in knowledge base). |
| 🧠 **Quizzes** | Per-organ or mixed multiple-choice quizzes with instant feedback. |
| 📊 **Progress dashboard** | The home page tracks how many organs you've explored and your best quiz score. |
| 🏆 **Quiz score history** | Every attempt is saved - see your recent scores and get a "new best!" callout. |
| 🔍 **Organ search** | Filter the gallery live by organ name or body system. |
| ⚖️ **Compare mode** | Pick any two organs and view their facts, parts and fun facts side by side. |
| 📲 **Installable & offline (PWA)** | Add it to your home screen; it keeps working offline after the first visit. |

## 🫁 Organs covered

Heart · Brain · Lungs · Kidney · Liver · Pelvis

## 🛠️ Tech stack

- **HTML, CSS, vanilla JavaScript** - no build step, no framework
- **[`<model-viewer>`](https://modelviewer.dev/)** for interactive 3D models and AR view
- **[AR.js](https://ar-js-org.github.io/AR.js-Docs/)** for marker-based AR scanning
- **Web Speech API** for text-to-speech narration
- **localStorage** for progress and quiz history (stays on the user's device)
- **Service Worker + Web App Manifest** for PWA / offline support
- **GitHub Pages** for hosting

## 📁 Project structure

```
index.html        Home: 3D gallery, progress dashboard, search
organ.html        Immersive study page (?id=heart, brain, ...)
scan.html         AR scanner
quiz.html         Quizzes + score history
compare.html      Side-by-side organ comparison
markers.html      Printable scan cards
css/style.css     Design system
js/
  organs.js       All organ content (facts, parts, quiz questions)
  home.js         Home page: gallery, search, progress panel
  study.js        Study page: hotspots, narration, guided tour
  quiz.js         Quiz engine + score history
  compare.js      Compare page logic
  progress.js     Studied-organs + quiz-history tracking (localStorage)
  assistant.js    Chat assistant
  ar-components.js, markers.js, ui.js
models/           3D organ models (.glb)
markers/          AR marker images
sw.js             Service worker (offline support)
```

## 🚀 Run it locally

No install needed - it's a static site. From the project folder:

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node
npx serve
```

Then open `http://localhost:8000`. (Use a local server rather than double-clicking `index.html`, since the service worker and camera need `http://localhost` or HTTPS.)

## 🔮 Future ideas

- More organs and body systems
- Dark/light theme toggle
- Bookmark favourite organs
- Spaced-repetition quiz mode

## 🙏 Credits

- 3D models © [HuBMAP Consortium](https://hubmapconsortium.org/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## 👩‍💻 Author

**Suneha** - Computer Science & Engineering student, Bengaluru
GitHub: [@sunehamanjunath](https://github.com/sunehamanjunath)
