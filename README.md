# 🧠 Synapse

> A mesmerizing 3D visualization of neural activity using the Hindmarsh-Rose mathematical model.

![Three.js](https://img.shields.io/badge/Three.js-0.160.0-black?logo=three.js)
![License](https://img.shields.io/badge/license-MIT-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript)

## ✨ Features

- **Hindmarsh-Rose Neural Model** — Real-time simulation of neuronal membrane potential dynamics
- **150,000 Points** — High-density particle system creating organic, flowing structures  
- **Custom GLSL Shaders** — Animated energy pulses flowing through the neural network
- **Bloom Post-Processing** — Beautiful, ethereal glow effects
- **3 Color Themes** — Cyber (blue), Solar (orange), Venom (green)
- **🎲 Parameter Randomization** — Generate unique neural patterns with a single click
- **Interactive Controls** — Orbit, zoom, and explore the visualization
- **Starfield Background** — Immersive cosmic environment

## 🚀 Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/synapse.git
   cd synapse
   ```

2. Open `index.html` in your browser:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   ```

3. Navigate to `http://localhost:8000`

> **Note:** Due to ES6 modules, you need to serve the file via HTTP. Opening directly from the filesystem won't work.

## 🎮 Controls

| Action | Control |
|--------|---------|
| Rotate | Click + Drag |
| Zoom | Scroll Wheel |
| Theme | Click theme buttons |
| Randomize | Click 🎲 Randomize button |

## 🔬 The Hindmarsh-Rose Model

The visualization is based on the **Hindmarsh-Rose model**, a system of ordinary differential equations that simulates the electrical activity of neurons:

```
dx/dt = y - a·x³ + b·x² - z + I
dy/dt = c - d·x² - y  
dz/dt = r·(s·(x - x₁) - z)
```

### Parameters

| Parameter | Description | Range |
|-----------|-------------|-------|
| `I` | External current input | 2.0 – 4.5 |
| `r` | Adaptation time scale (damping) | 0.001 – 0.015 |
| `s` | Adaptation coupling strength | 3.0 – 5.0 |
| `a` | Cubic term coefficient | 0.5 – 1.5 |
| `b` | Quadratic term coefficient | 2.5 – 3.5 |
| `c` | Recovery variable coefficient | 0.5 – 1.5 |
| `d` | Recovery x² coefficient | 4.0 – 6.0 |
| `x₁` | Leftmost equilibrium | -2.0 – -1.2 |

## 🛠️ Tech Stack

- **[Three.js](https://threejs.org/)** — 3D graphics library
- **WebGL** — Hardware-accelerated rendering
- **GLSL** — Custom vertex and fragment shaders
- **ES6 Modules** — Modern JavaScript imports

## 📁 Project Structure

```
synapse/
├── index.html      # Main application (self-contained)
└── README.md       # Documentation
```

## 🎨 Themes

| Theme | Primary Color | Vibe |
|-------|---------------|------|
| **Cyber** | `#00d2ff` | Cool, technological |
| **Solar** | `#ffaa00` | Warm, energetic |
| **Venom** | `#55ff55` | Organic, bio-luminescent |

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Hindmarsh-Rose Model](https://en.wikipedia.org/wiki/Hindmarsh%E2%80%93Rose_model) — Mathematical foundation
- [Three.js](https://threejs.org/) — Incredible 3D library
- [Google Fonts (Rajdhani)](https://fonts.google.com/specimen/Rajdhani) — Clean, futuristic typography

---

<p align="center">
  Made with 💜 and neurons
</p>
