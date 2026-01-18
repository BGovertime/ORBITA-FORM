# 🌀 ORBITA-FORM-PRO

### Intelligent 2D → 3D Design Platform with Human-Centered AI

> **Sketch freely. Think smarter. Build in 3D.**
>
> ORBITA FORM PRO is a next-generation design tool that seamlessly transforms 2D sketches into intelligent 3D models, combining manual craftsmanship with AI-assisted design thinking.

---

## 🚀 What is ORBITA FORM?

ORBITA FORM PRO is a **lightweight, modern CAD-like design system** inspired by the simplicity of sketching and empowered by contemporary AI.

It is designed for:

* Architects & interior designers
* Product & furniture designers
* Makers, DIY creators, and educators
* Anyone who wants **creative freedom without heavy CAD complexity**

Unlike traditional CAD software, ORBITA FORM keeps **human creativity at the center**, while AI acts as a **mentor and co-designer**, not a replacement.

---

## ✨ Core Features

### ✍️ Freeform 2D Drafting

* Grid-based and freehand sketching
* Optional constraints (parallel, equal, angle)
* Sketch like drawing on paper, but smarter

### 🧱 Instant 2D → 3D Modeling

* Push / Pull extrusion
* Revolve, Loft, Sweep
* Real-time geometry generation
* Fully editable and non-destructive

### 🧠 Parametric Object System

* Objects defined by parameters, not static meshes
* Live updates when values change
* Ideal for iterative design and experimentation

### 🤖 AI Design Companion

* Natural language prompts
* Design feedback and suggestions
* Handles repetitive and complex operations
* Explains *why* changes are recommended

### 🔌 Plugin Architecture

* Extend tools without modifying the core
* Community-driven features
* Safe sandboxed API

### 📐 Professional Export

* STL (3D printing)
* STEP (CAD)
* DXF (2D drafting)
* OBJ (visualization)

### ⚡ Lightweight Desktop App

* Built with **Tauri**
* Fast startup, low memory usage
* Offline-first workflow

---

## 🧠 Design Philosophy

**Human-First Design**

* Manual modeling is always available
* AI never forces decisions

**AI as a Mentor**

* Suggests, explains, and assists
* Never replaces creative intent

**One Continuous Flow**

* 2D sketch → 3D form → refinement
* No context switching

**Lightweight but Capable**

* Modern rendering
* Minimal system overhead

---

## 🖥 UX Overview

```
┌──────────────┬───────────────────────────────┬──────────────┐
│ Tool Dock    │         Design Canvas         │ AI Companion │
│              │     (2D / 3D Hybrid Space)    │              │
│ Sketch       │                               │ Prompt       │
│ Form         │                               │ Feedback     │
│ Modify       │                               │ Suggestions  │
│ Parametric   │                               │ History      │
└──────────────┴───────────────────────────────┴──────────────┘
```

* Canvas-first interface
* Dockable and flexible UI
* AI panel appears only when needed

---

## 🧱 Parametric Object Model

```js
ParametricObject {
  id
  baseSketch2D
  parameters {
    width
    height
    depth
    thickness
  }
  constraints []
  generateGeometry()
}
```

Every object is defined by logic and parameters, allowing:

* Rapid iteration
* Design exploration
* AI-assisted optimization

---

## 🤖 AI Architecture

```
User Prompt
   ↓
Prompt Parser
   ↓
Intent Resolver
   ↓
┌──────────────┬──────────────┐
│ Local AI     │ Cloud AI     │
│ (Fast)       │ (Advanced)  │
└──────────────┴──────────────┘
```

### Local AI (Offline)

* Rule-based analysis
* Geometry validation
* Structural suggestions

### Cloud AI (Optional)

* Large language models
* Design reasoning
* Generative geometry

**Privacy-first:**
Cloud AI is always opt-in.

---

## 📁 Project Structure

```
orbita-form/
├── src/                # Frontend application
│   ├── core/           # Scene, state, history
│   ├── tools/          # Manual modeling tools
│   ├── ai/             # AI logic & prompt parsing
│   ├── ui/             # UI components
│   └── utils/
│
├── src-tauri/           # Desktop application core
├── docs/                # Design documents
├── assets/
├── README.md
└── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites

* Node.js (LTS)
* Rust (for Tauri)

### Install & Run

```bash
git clone https://github.com/yourname/orbita-form.git
cd orbita-form
npm install
npm run tauri dev
```

---

## 🛣 Roadmap

### Phase A – Foundation

* [x] 2D Draft → 3D Form
* [x] AI Prompt Assist
* [x] Undo / History
* [x] Parametric Core

### Phase B – Intelligence

* [ ] Advanced Local AI
* [ ] Cloud AI Integration
* [ ] Design Optimization Feedback

### Phase C – Ecosystem

* [ ] Plugin Marketplace
* [ ] Asset Library
* [ ] Collaboration Mode

---

## 🤝 Contributing

Contributions are welcome:

* Feature plugins
* UX improvements
* AI enhancements
* Documentation

Please open an issue or submit a pull request.

---

## 📜 License

MIT License
Free to use, modify, and distribute.

---

## 🌍 Vision

> ORBITA FORM PRO is not just a modeling tool.
> It is a **thinking system for modern designers**,
> where human creativity and artificial intelligence evolve together.
