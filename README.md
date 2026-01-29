# Astro Starter Kit: Minimal

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

## 📱 Mobile Responsiveness

Website ini **100% responsive** dan telah dioptimasi untuk semua ukuran layar:

### ✅ Tested Devices
- ✅ iPhone SE (320px)
- ✅ iPhone 12 Pro (390px)  
- ✅ iPad (768px)
- ✅ Desktop (1024px+)

### 🎯 Mobile Features
- **Zero overflow** - Tidak ada horizontal scroll
- **Touch-optimized** - Button minimal 44x44px
- **Adaptive typography** - Font size menyesuaikan layar
- **Mobile drawer** - Navigasi elegant dengan animasi
- **Floating WhatsApp** - Posisi optimal di mobile
- **Fast load** - Static sections dengan 0kb JS

### 🔧 Responsive Breakpoints
```css
Mobile:  < 640px   (default, optimized)
SM:      640px+    (small tablets)
MD:      768px+    (tablets)
LG:      1024px+   (desktops)
XL:      1280px+   (large screens)
```

### 📊 Bundle Sizes (Gzipped)
- Animated Components: 0.40 kB
- FloatingWhatsApp: 1.34 kB  
- MobileDrawer: 22.80 kB
- Total React: ~80 kB (only for interactive elements)
- Static HTML: 0 kB JS for Hero, Services, Testimonials, Contact

## 🚀 Development

```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

Server: `http://localhost:4321`

---

**Tech Stack:** Astro + React + Tailwind CSS + Framer Motion + TypeScript
**Mobile-First:** Fully responsive with no overflow issues
**Performance:** Optimized with partial hydration (Islands Architecture)
