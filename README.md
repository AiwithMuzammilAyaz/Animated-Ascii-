# ✨ Animated ASCII Portrait

### Turn any photo into a living, breathing work of ASCII art.

Transform an ordinary photograph into a cinematic animated portrait made entirely of glowing, colorful ASCII characters.

Your portrait breathes, blinks, follows your cursor with its eyes, and moves its hair with the wind — all inside your browser.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript"/>
&#x20; \<img src="[https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" alt="HTML5"/>
&#x20; \<img src="[https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" alt="CSS3"/>
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green?style=for-the-badge](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)" alt="MIT License"/>
\</p>

\<p align="center">
&#x20; \<b>No frameworks. No dependencies. No build tools.\</b>\<br/>
&#x20; Just HTML, CSS, JavaScript and Canvas.
\</p>

---

## 🚀 Experience the Magic

**Animated ASCII Portrait** converts your photo into a dynamic ASCII experience.

- 🎭 Cinematic portrait reveal
- 👀 Interactive eye tracking
- 😉 Natural blinking animation
- 🌬️ Realistic hair movement
- 🫁 Subtle breathing effects
- ✨ Glowing characters and particles
- 🖱️ Interactive cursor effects
- 🎨 Dark and paper themes
- 📸 Export portraits as PNG

Your photo is processed locally in your browser. It is not uploaded to an external server by this application.

---

## ⚡ Get Started in 30 Seconds

### 1. Download the project

```bash
git clone https://github.com/AiwithMuzammilAyaz/Animated-Ascii-.git
```

### 2. Open the project

```bash
cd Animated-Ascii-
```

### 3. Launch the application

Double-click `index.html` to open it in your browser.

Alternatively, use a local development server.

### 4. Create your portrait

1. Click **Choose a photo**.
2. Select your photograph or drag and drop it.
3. Press `C` to activate setup mode.
4. Click the left eye, right eye and bottom of the chin.
5. Watch your portrait come alive!

That's it. No installation or dependencies required for the basic experience.

---

## 🎨 Features

| Feature             | Description                                     |
| ------------------- | ----------------------------------------------- |
| Cinematic Reveal    | Dramatic opening animation with zoom and fade   |
| ASCII Rendering     | Converts image brightness into ASCII characters |
| Eye Tracking        | Eyes follow your cursor                         |
| Blinking            | Animated eyelids and natural blinking           |
| Hair Physics        | Individual strands react to wind                |
| Breathing           | Subtle body movement                            |
| Interactive Ripples | Cursor and click-based visual effects           |
| Color Glow          | Glowing characters with original photo colors   |
| Dark / Paper Mode   | Two visual themes                               |
| PNG Export          | Save your current portrait                      |
| Reduced Motion      | Respects system motion preferences              |

---

## 🛠️ Technology Stack

- **HTML5** — Application structure
- **CSS3** — Layout, effects and visual presentation
- **Vanilla JavaScript** — Animation and interactions
- **Canvas API** — Image processing and ASCII rendering
- **Node.js** — Optional photo embedding utility

No external JavaScript libraries are required.

---

## 📂 Project Structure

```text
Animated-Ascii/
│
├── index.html
├── style.css
├── animated-ascii.js
├── portrait.js
├── LICENSE
├── README.md
│
└── tools/
    └── embed-photo.js
```

### Main Files

| File                   | Purpose                               |
| ---------------------- | ------------------------------------- |
| `index.html`           | Main application                      |
| `style.css`            | Styling and visual effects            |
| `animated-ascii.js`    | Rendering, animation and interactions |
| `portrait.js`          | Default portrait settings             |
| `tools/embed-photo.js` | Photo embedding utility               |
| `LICENSE`              | MIT License                           |

---

## 🎮 Keyboard Controls

| Key / Action   | Function                              |
| -------------- | ------------------------------------- |
| Mouse Movement | Move eyes and create visual ripples   |
| Click / Tap    | Create interactive ripple effects     |
| `C`            | Enter portrait setup mode             |
| `D`            | Display photo and coordinate overlays |
| `T`            | Switch between Dark and Paper themes  |
| `S`            | Export current frame as PNG           |
| `R`            | Replay cinematic reveal               |
| Drag & Drop    | Load another photograph               |

---

## 🖼️ Make Your Portrait Permanent

Want your own portrait to load automatically whenever the application opens?

You can embed your photo into a JavaScript file.

### Requirements

- Node.js
- A photograph
- A terminal

### Step 1 — Add your photo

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
2. Press `C`.
3. Select both eyes and the chin.
4. Copy the generated coordinate settings.
5. Open `my-portrait.js`.
6. Replace the `eyes` and `face` settings with your coordinates.
7. Save and reload the page.

Your customized portrait is now ready.

### 🔒 Privacy Notice

Your photo is processed locally in the browser.

The generated `my-portrait.js` contains your photograph and should be treated as private.

Never commit personal photographs or generated portrait files to a public repository unless you intentionally want to publish them.

---

## ⚙️ Customization

You can customize the animation and portrait settings.

### Portrait Settings

| Setting   | Purpose                      |
| --------- | ---------------------------- |
| `eyes`    | Eye positions and dimensions |
| `face`    | Face boundary                |
| `wind`    | Hair movement direction      |
| `body`    | Body and clothing regions    |
| `hand`    | Hand outline                 |
| `fingers` | Finger positions             |

### Animation Settings

Inside `animated-ascii.js`, you can adjust:

| Constant         | Default             | Purpose                       |
| ---------------- | ------------------- | ----------------------------- |
| `CHAR_SIZE`      | `9.5`               | ASCII character size          |
| `RAMP`           | `" .:-~=+*?!7%8@0"` | Character brightness sequence |
| `REVEAL_SECONDS` | `3.4`               | Opening animation duration    |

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

The result is a living portrait created entirely from text characters.

---

## 🔐 Privacy & Security

- No external image upload is required.
- Image processing happens locally in the browser.
- No third-party JavaScript libraries are required.
- Personal portrait files should remain excluded from public commits.

Always review `.gitignore` before publishing personal files.

---

## 📸 Share Your Creation

Create your own animated ASCII portrait and share the experience!

If you customize the project, consider sharing your version and improvements.

---

## 👨‍💻 Developer

**Muzammil Ayaz**

Computer Science Student | Software Developer | AI & Creative Technology

\<p align="center">   \<a href="[https://www.instagram.com/aiwithmuzammil?hvrq=MTRiemd4OXJzbW95dw==](https://www.instagram.com/aiwithmuzammil?hvrq=MTRiemd4OXJzbW95dw==)">     \<img src="[https://img.shields.io/badge/Instagram-Follow%20%40aiwithmuzammil-E4405F?style=for-the-badge&logo=instagram&logoColor=white](https://img.shields.io/badge/Instagram-Follow%20%40aiwithmuzammil-E4405F?style=for-the-badge\&logo=instagram\&logoColor=white)" alt="Follow on Instagram"/>   \</a> \</p>

---

## ⭐ Support the Project

If you find this project interesting:

- Give this repository a ⭐ Star.
- Share it with other developers.
- Build your own creative version.
- Contribute improvements.

**Built with creativity, code and a little bit of magic.**

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

Feel free to use, modify and share it under the terms of the license.
