# ✨ Animated ASCII Portrait

<p align="center">
  <img src="preview.webp" alt="Animated ASCII Portrait Preview" width="100%"/>
</p>

<h3 align="center">Turn any photo into a living, breathing work of ASCII art.</h3>

<p align="center">
  Transform an ordinary photograph into a cinematic animated portrait made entirely of glowing, colorful ASCII characters.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">
  <b>No frameworks. No dependencies. No build tools.</b><br/>
  Just HTML, CSS, JavaScript and Canvas.
</p>

---

## 🚀 Experience the Magic

Animated ASCII Portrait transforms your photograph into a dynamic visual experience.

Your portrait breathes, blinks, follows your cursor with its eyes, and moves its hair with the wind — all inside your browser.

### ✨ Features

| Feature | Description |
|---|---|
| 🎭 Cinematic Reveal | Dramatic opening animation with zoom and fade |
| 🔤 ASCII Rendering | Converts image brightness into ASCII characters |
| 👀 Eye Tracking | Eyes follow your cursor |
| 😉 Blinking | Animated eyelids and natural blinking |
| 🌬️ Hair Physics | Individual strands react to wind |
| 🫁 Breathing | Subtle body movement |
| ✨ Interactive Ripples | Cursor and click-based visual effects |
| 🎨 Color Glow | Glowing characters with original photo colors |
| 🌙 Dark / Paper Mode | Two visual themes |
| 📸 PNG Export | Save your current portrait |
| ♿ Reduced Motion | Respects system motion preferences |

---

## ⚡ Get Started

### 1. Clone the repository

```bash
git clone https://github.com/AiwithMuzammilAyaz/Animated-Ascii-.git
```

### 2. Open the project folder

```bash
cd Animated-Ascii-
```

### 3. Launch the application

Open `index.html` directly in your browser.

Alternatively, run a local development server.

### 4. Create your portrait

1. Click **Choose a photo**.
2. Select your photograph or drag and drop it.
3. Press `C` to activate setup mode.
4. Click the left eye, right eye and bottom of the chin.
5. Watch your portrait come alive!

No installation or dependencies are required for the basic experience.

---

## 🎮 Keyboard Controls

| Key / Action | Function |
|---|---|
| Mouse Movement | Move eyes and create visual ripples |
| Click / Tap | Create interactive ripple effects |
| `C` | Enter portrait setup mode |
| `D` | Display photo and coordinate overlays |
| `T` | Switch between Dark and Paper themes |
| `S` | Export current frame as PNG |
| `R` | Replay cinematic reveal |
| Drag & Drop | Load another photograph |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Layout, styling and visual effects |
| Vanilla JavaScript | Animation and interactions |
| Canvas API | Image processing and ASCII rendering |
| Node.js | Optional photo embedding utility |

**Why Vanilla JavaScript?**

This project demonstrates how powerful browser-native technologies can be without depending on large frameworks or external JavaScript libraries.

---

## 📂 Project Structure

```text
Animated-Ascii-/
│
├── index.html
├── style.css
├── animated-ascii.js
├── portrait.js
├── preview.webp
├── LICENSE
├── README.md
│
└── tools/
    └── embed-photo.js
```

### Main Files

| File | Purpose |
|---|---|
| `index.html` | Main application |
| `style.css` | Styling and visual effects |
| `animated-ascii.js` | Rendering, animation and interactions |
| `portrait.js` | Default portrait settings |
| `preview.webp` | Project preview image |
| `tools/embed-photo.js` | Photo embedding utility |
| `LICENSE` | MIT License |

---

## 🖼️ Make Your Portrait Permanent

Want your own portrait to load automatically whenever the application opens?

You can use the optional photo embedding utility.

### Requirements

- Node.js
- A photograph
- A terminal

### Step 1 — Add your photograph

Place your photo inside the project directory.

Example:

```text
my-photo.jpg
```

### Step 2 — Generate the portrait file

Run:

```bash
node tools/embed-photo.js my-photo.jpg
```

This generates:

```text
my-portrait.js
```

### Step 3 — Configure your portrait

1. Open `index.html`.
2. Press `C` to enter setup mode.
3. Select both eyes and the chin.
4. Copy the generated coordinate settings.
5. Open `my-portrait.js`.
6. Update the `eyes` and `face` settings with your coordinates.
7. Save and reload the page.

Your customized portrait is now ready.

### 🔒 Privacy Notice

Your photograph is processed locally in the browser.

The generated `my-portrait.js` contains your photograph and should be treated as private.

**Never commit personal photographs or generated portrait files to a public repository unless you intentionally want to publish them.**

---

## ⚙️ Customization

You can customize portrait settings and animation behavior.

### Portrait Settings

| Setting | Purpose |
|---|---|
| `eyes` | Eye positions and dimensions |
| `face` | Face boundary |
| `wind` | Hair movement direction |
| `body` | Body and clothing regions |
| `hand` | Hand outline |
| `fingers` | Finger positions |

### Animation Settings

Inside `animated-ascii.js`, you can adjust:

| Constant | Default | Purpose |
|---|---:|---|
| `CHAR_SIZE` | `9.5` | ASCII character size |
| `RAMP` | `" .:-~=+*?!7%8@0"` | Character brightness sequence |
| `REVEAL_SECONDS` | `3.4` | Opening animation duration |

Experiment with these settings to create your own visual style.

---

## 💡 Tips for Better Results

**Background**
- Plain white or light backgrounds work best.
- Transparent PNG images are also suitable.

**Lighting**
- Use evenly lit photographs.
- Maintain clear contrast between the face and background.

**Framing**
- Head-and-shoulders photographs work well.
- Keep the face around the upper-middle area.

**Image Resolution**
- Around 700–1200 pixels wide is generally sufficient.

---

## 🧠 How It Works

The application uses a hidden canvas to process the original photograph.

1. The image is drawn onto a smaller canvas.
2. Pixel brightness determines which ASCII character is displayed.
3. Each character inherits the corresponding image color.
4. Background removal and edge fading create a borderless portrait.
5. Animation adds movement to characters, hair and body regions.
6. Cursor interaction controls eye movement and visual effects.

The result is a dynamic portrait created entirely from text characters.

---

## 🔐 Privacy & Security

- No external image upload is required by the basic application.
- Image processing happens locally in the browser.
- No third-party JavaScript libraries are required.
- Personal portrait files should remain excluded from public commits.
- Review `.gitignore` before publishing personal files.

---

## 📸 Share Your Creation

Create your own animated ASCII portrait and share your experience!

If you customize the project, consider sharing your version and improvements.

If you find the project interesting, give the repository a ⭐ Star.

---

## 👨‍💻 Developer

<p align="center">
  <b>Muzammil Ayaz</b>
  <br/>
  Computer Science Student | Software Developer | AI & Creative Technology
</p>

<p align="center">
  <a href="https://www.instagram.com/aiwithmuzammil/">
    <img src="https://img.shields.io/badge/Instagram-Follow%20%40aiwithmuzammil-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
  </a>
</p>

---

## ⭐ Support the Project

If you find this project interesting:

- ⭐ Star this repository.
- 🔗 Share it with other developers.
- 🛠️ Build your own creative version.
- 💡 Contribute improvements.

<p align="center">
  <b>Built with creativity, code and a little bit of magic. ✨</b>
</p>

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

Feel free to use, modify and share it under the terms of the license.
