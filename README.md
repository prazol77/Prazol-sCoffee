# Prazol's Coffee — 3D Premium Website

A visually stunning, award-winning 3D website for the premium coffee brand **Prazol's Coffee**.

## Tech Stack
- **React 18** + **Vite 5**
- **Three.js** via **React Three Fiber (R3F)**
- **@react-three/drei** helpers (Float, Sparkles, Environment)
- **GSAP ScrollTrigger** (scroll-based camera journeys)
- **Cormorant Garamond** + **Jost** fonts (Google Fonts)

## Features
- 🎯 Cinematic 3D coffee cup hero with realistic materials & lighting
- 💨 Animated steam particle system rising from the cup
- ☕ Orbiting coffee beans in 3D space
- 📸 Scroll-based camera journey through 5 scenes
- 🖱️ Mouse parallax & 3D card tilt effects
- ✨ Gold sparkle particles in the background
- 🌙 Custom cursor with follower
- 📱 Responsive for desktop & mobile
- 🔍 SEO meta tags included

## Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn

### Installation

```bash
cd prazols-coffee
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
prazols-coffee/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── CustomCursor.jsx     # Animated cursor
│   │   ├── Footer.jsx           # Footer
│   │   ├── LoadingScreen.jsx    # Intro loading animation
│   │   ├── Navbar.jsx           # Sticky navigation
│   │   └── Scene3D.jsx          # All Three.js / R3F 3D objects
│   ├── sections/
│   │   ├── HeroSection.jsx      # Hero with brand name & CTA
│   │   ├── AboutSection.jsx     # Story & stats
│   │   ├── ProductsSection.jsx  # 3D tilt product cards
│   │   ├── MenuSection.jsx      # Tabbed menu overlay
│   │   └── ContactSection.jsx  # Contact form
│   ├── styles/
│   │   └── global.css           # CSS variables, base styles
│   ├── App.jsx                  # Root component + Canvas
│   └── main.jsx                 # Entry point
├── index.html                   # SEO meta tags
├── vite.config.js
└── package.json
```

## Customization

### Colors
Edit CSS variables in `src/styles/global.css`:
```css
:root {
  --gold: #c8a96e;        /* Primary gold accent */
  --cream: #f5ede0;       /* Text color */
  --brown-deep: #1a0e07;  /* Background */
}
```

### Products
Edit the `products` array in `src/sections/ProductsSection.jsx`.

### Menu Items
Edit the `menuItems` object in `src/sections/MenuSection.jsx`.

### 3D Scene
The 3D coffee cup, beans, and particles are all in `src/components/Scene3D.jsx`.
To add a real `.glb` model, use `useGLTF` from `@react-three/drei` and replace the `CoffeeCup` component.

## Performance Notes
- Uses `dpr={[1, 2]}` for adaptive pixel ratio
- 3D scene uses `powerPreference: 'high-performance'`
- Intersection Observer used for section animations (no GSAP dependency for UI)
- Particles capped at sensible counts for 60fps

## Adding a Real 3D Model

```jsx
import { useGLTF } from '@react-three/drei'

function CoffeeCupModel() {
  const { scene } = useGLTF('/models/coffee-cup.glb')
  return <primitive object={scene} />
}
```

Drop your `.glb` file into `/public/models/` and update the import path.
