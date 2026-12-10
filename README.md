<div align="center">

# 🦐 ShrimpCheck

**The privacy-first desk-posture checker that roasts your spine.**
Snap a coworker (or yourself), get a 0–100 **Shrimp Score**, and share a receipt-style diagnosis card — all without a single photo leaving your device.

[**Live Demo**](https://yuterigele.github.io/shrimp-check/) · [Report a Bug](https://github.com/yuterigele/shrimp-check/issues) · [⭐ Star this repo](https://github.com/yuterigele/shrimp-check)

![zero build](https://img.shields.io/badge/build-none-brightgreen)
![single file](https://img.shields.io/badge/files-1_HTML-blue)
![privacy](https://img.shields.io/badge/photo_uploads-0-success)
![languages](https://img.shields.io/badge/i18n-zh%20%7C%20en%20%7C%20ja%20%7C%20ko%20%7C%20es-orange)

</div>

---

## ✨ Highlights

- 🦐 **A shrimp that bends with you.** The mascot is drawn live with the Canvas API and its spine curl is tied to your score: upright at 0 %, a slight hunch around 50 %, and a sweating, question-marking deep-sea **C-shrimp** at 85 %+. It appears both in the app and on the exported card.
- 🧾 **Shareable diagnosis cards.** Export a thermal-receipt or cyber-dark PNG card. It is rendered as a native `<img>`, so you can long-press to save on mobile or take a clean screenshot in the built-in modal.
- 🎲 **Roasts that don't get old.** Five tiers × five hand-written office roasts, plus a **"Roast Me Again"** button that re-rolls the line and refreshes the card instantly.
- 🪑 **Desk-proof "Upper-Body Mode".** When the desk hides the hips (`hip.visibility < 0.4`), the app automatically scores head tilt and neck load from **ear + shoulder only**, so a hidden torso can't fake a slouch.
- 🖐️ **Draggable skeleton.** Every joint can be nudged. First-time users get a soft breathing halo on the handles, and phones get a tiny `navigator.vibrate(15)` tick when you snap into alignment or cross the 80 % "heavy shrimp" line.
- 🌍 **5 languages:** 中文 · English · 日本語 · 한국어 · Español.
- ⚔️ **Serverless coworker PK.** Challenge links carry the joint coordinates in the URL itself — no backend, no database.
- 📦 **Zero build.** One `index.html`. No `npm install`, no bundler, no framework.

---

## 🔒 Zero-Upload Privacy: How It Works

ShrimpCheck has **no backend**. There is no server endpoint to receive an image, no analytics beacon, and no cookie. (The only thing stored locally is a one-bit `localStorage` flag remembering that you've seen the "drag the dots" hint.)

1. **Your photo stays in memory.** Choosing or capturing a photo gives the page a local `File`/`ImageBitmap` object. It is drawn onto an in-page `<canvas>`; it is never passed to `fetch`, `XMLHttpRequest`, `sendBeacon`, or a form.
2. **Pose detection runs on-device.** [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) is executed in your browser through WebAssembly (CPU delegate). Inference happens locally; only the *model files* are downloaded.
3. **Privacy mask.** Choose **Skeleton Only** (default for presets), **Heavy Blur**, or **Original** — the exported card only contains what you see on the canvas.
4. **Export is client-side.** The card is composed on an off-screen canvas and turned into a PNG data URL right in the page.
5. **Verify it yourself.** Open DevTools → *Network* and use the app: the only requests are the one-time model/WASM downloads (jsDelivr + Google Storage). No request ever carries image data.

> **Heads-up:** the MediaPipe runtime (`@mediapipe/tasks-vision`) and the lightweight pose model are fetched from public CDNs on first load. If the CDN is unreachable the app still works in manual mode (drag joints or use the 2-tap calibration). For a fully air-gapped build, download those assets and change the two URLs in `initMediaPipeBackground()` to relative paths.

---

## 📐 The 3D Oblique-Angle Algorithm (in a nutshell)

Most posture apps assume a perfect side photo. Real office snapshots are taken at 30–60° diagonals, which makes the head look *less* forward than it really is. ShrimpCheck corrects for that:

1. **Landmarks.** MediaPipe returns 2D image landmarks and 3D *world* landmarks. We pick the camera-facing side (higher ear + shoulder visibility) and use **nose, ear, shoulder, hip**.
2. **Camera yaw from the shoulders.** From the world-space shoulder vector we estimate how far the person is turned away from a true profile:
   `yaw = |atan2(Δx, Δz)|`, `oblique = min(65°, |90° − yaw|)`.
3. **Perspective correction.** Horizontal offsets are divided by `cos(oblique)` (floored at 0.52 to avoid blow-ups), recovering the true forward displacement:
   `forward = (Δx · facing) / cos(oblique)`, `angle = atan2(forward, Δy_up)`.
4. **Metrics.**
   - **Head tilt (craniovertebral-style angle):** shoulder → ear vector vs. vertical, plus a small term for downward gaze pitch (ear → nose) to catch "laptop neck".
   - **C-curve:** how much the neck leans beyond the torso (`neck − torso`), measured from hip → shoulder.
   - **Neck load:** the head-tilt angle is mapped onto the widely cited load table (0° ≈ 12 lb → 60° ≈ 60 lb) by interpolation.
5. **Shrimp Score (0–100).** A weighted blend of neck, curve and slump penalties. In **Upper-Body Mode** the torso terms are dropped and the score is driven by neck penalty alone.
6. **Mascot curl.** The score drives a piecewise curl table (0 % → 0°, 50 % → ~46°, 85 % → ~190°, 100 % → ~230° total spine turn) that is distributed along eight body segments.

> ⚠️ ShrimpCheck is an entertainment / awareness tool, not a medical device.

---

## 🚀 One-Click Deploy to GitHub Pages

Because the whole app is a single static file, deployment takes about a minute.

### Option A — GitHub web UI (no git needed)

1. Create a new public repository named **`shrimp-check`**.
2. Click **Add file → Upload files**, drop in `index.html` and `README.md`, then **Commit**.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = `main`**, **Folder = `/ (root)`**, and click **Save**.
5. After ~1 minute your site is live at `https://yuterigele.github.io/shrimp-check/`.

### Option B — Command line

```bash
git init
git add index.html README.md
git commit -m "feat: ShrimpCheck"
git branch -M main
git remote add origin https://github.com/yuterigele/shrimp-check.git
git push -u origin main
# then: Settings → Pages → Deploy from a branch → main / (root)
```

### Option C — GitHub CLI

```bash
gh repo create shrimp-check --public --source=. --push
gh api -X POST repos/:owner/shrimp-check/pages -f "source[branch]=main" -f "source[path]=/"
```

### If you fork this repo

Replace `yuterigele` with your own GitHub username in:

| File | What to change |
| --- | --- |
| `index.html` | the `⭐ Star on GitHub` button `href`, plus the `REPO_URL` / `REPO_SHORT` constants (shown in the card watermark and the copied report) |
| `README.md` | the demo, issue, and clone links |

```bash
# macOS / Linux
sed -i 's/yuterigele/octocat/g' index.html README.md
# Windows PowerShell
(Get-Content index.html) -replace 'yuterigele','octocat' | Set-Content index.html
```

### Run locally

Camera capture and the file picker work over `file://`, but the MediaPipe WASM loader prefers HTTP:

```bash
python -m http.server 8080   # then open http://localhost:8080
```

---

## 🧩 Project Structure

```
shrimp-check/
├── index.html   # HTML + CSS + JS, all inline (the entire app)
└── README.md
```

Design constraints we keep on purpose:

- **Single file, zero build** — no `package.json`, no transpiler.
- **No photo upload logic, ever.**
- **Mobile first** — no horizontal scroll at 375 px; the exported card is a plain `<img>` so long-press-to-save works in mobile browsers.
- **All strings in 5 languages** — add new copy to every locale in the `I18N` table.

---

## 🤝 Contributing

Roast ideas, new languages and posture-math improvements are very welcome. Open an issue or a PR — and if ShrimpCheck made you sit up straight, please consider leaving a ⭐.

## 📄 License

Add a `LICENSE` file before publishing (MIT is a good default for a project like this).
