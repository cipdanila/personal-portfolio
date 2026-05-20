# Personal Portfolio Webpage

An accessibility-first, highly responsive digital business card and engineering portfolio built as the final project for the freeCodeCamp Responsive Web Design certification. 

This architecture showcases a completely zero-dependency system that seamlessly handles complex visual states and modern user interface controls using pure semantic HTML5 and CSS3.

## 🚀 Key Engineering Features

- **No-JS Theme Engine (Light/Dark Mode)**: Implements an advanced user-controlled theme switcher utilizing the modern CSS `:has()` pseudo-class selector combined with central design tokens. Changes the global paint hierarchy instantly without injecting external blocking JavaScript scripts.
- **Strict Accessibility (WCAG AA/AAA)**: Engineered and verified against rigorous accessibility criteria. Incorporates high-contrast color metrics, explicit form component associations (`<label for="...">`), fluid viewport typography scales (`clamp()`), and visual asset descriptors.
- **Motion Sensitive Architecture**: Fully compliant with vestibular motion safety triggers via `prefers-reduced-motion: reduce`. Automatically freezes high-speed transition steps and smooth scrolling metrics to protect users prone to motion-induced discomfort.
- **Mobile-First Breakpoint Architecture**: Designed natively for fluid constraints on compact layouts, utilizing Flexbox wrapping techniques and defensive CSS Grid templates (`auto-fit`, `minmax`) to scale gracefully up to ultra-wide displays.
- **Cascading Scroll Targets**: Implements native `scroll-margin-top` offset mechanics tied to the fixed navbar layout, protecting header anchoring from obscuring context headings upon navigation jumps.

## 📁 Repository Blueprint

```text
personal-portfolio/
├── index.html       # Semantically organized markup tree structures
├── style.css        # Centralized tokens, layout grids, and theme switcher mechanics
└── README.md        # Technical deployment documentation
```

## 🛠️ Tech Stack & Workspace Environment

- **Operating System**: Ubuntu Linux
- **Integrated Development Environment (IDE)**: Visual Studio Code + Live Server Extension
- **Core Languages**: HTML5 (Semantic Anchors), CSS3 (Design Tokens, Selectors, Layout Modules)

## 🏆 Featured Case Studies Included

1. **Heliocentric Solar System Simulator 🌌**: An intricate celestial tracker module incorporating nested rotational keyframe mechanics and multi-nested orbital matrices.
2. **Interactive CSS House Painting 🏠**: A responsive layout configuration adapting City Skyline metrics to model traditional Romanian architecture (Bojdeuca Ticău Edition), handling light physics states.
3. **Iasi Eco-Mobility Landing Page 🚲**: An accessibility-focused commercial template implementing specialized forest green color schemes and pure CSS pricing logic blocks.

---
Developed with passion by Ciprian Danila — Pushing the limits of semantic web layouts.
