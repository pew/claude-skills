---
name: js-ts-tooling
description: JavaScript/TypeScript project tooling standards using Vite for build tooling, Prettier for code formatting, and Tailwind CSS for styling. Use when working with JavaScript/TypeScript projects, creating new projects, setting up build tools, formatting code, or implementing CSS/styling.
---

# JavaScript/TypeScript Tooling

## Core Standards

- **Build Tool**: Vite
- **Code Formatting**: Prettier
- **Styling**: Tailwind CSS (v4)

## Vite - Build Tool

**Fast dev server using native ES modules. Instant HMR. Zero config.**

**Official Docs:** https://vite.dev/

### Quick Start

```bash
npm create vite@latest my-project
cd my-project
npm install
npm run dev
```

### Key Commands

```bash
npm run dev      # Dev server (localhost:5173)
npm run build    # Production build
npm run preview  # Preview production build
```

**Configuration:** https://vite.dev/config/
**Framework Guides:** https://vite.dev/guide/#trying-vite-online

---

## Prettier - Code Formatter

**Opinionated formatter. Format on save. Zero debate.**

**Official Docs:** https://prettier.io/

### Quick Start

```bash
npm install --save-dev prettier
npx prettier --write .
```

## Tailwind CSS v4 - Styling

**Utility-first CSS. CSS-first configuration. No config file needed.**

**Official Docs:** https://tailwindcss.com/

### Setup with Vite

```bash
npm install tailwindcss @tailwindcss/vite
```

**vite.config.js:**
```javascript
import tailwindcss from '@tailwindcss/vite'

export default {
  plugins: [tailwindcss()]
}
```

**Your CSS file (src/index.css):**
```css
@import "tailwindcss";
```

That's it. No config file. No content array. Automatic detection.

### Customization (Optional)

Add `@theme` directive in your CSS:

```css
@import "tailwindcss";

@theme {
  --color-primary: #ff0000;
  --font-display: "Inter", sans-serif;
}
```

### Usage

```html
<button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
  Click me
</button>
```

**Installation Guide:** https://tailwindcss.com/docs/installation
**Tailwind v4 Changes:** https://tailwindcss.com/blog/tailwindcss-v4
**Upgrade from v3:** https://tailwindcss.com/docs/upgrade-guide

---

## Typical Setup

```bash
# 1. Create Vite project
npm create vite@latest my-app -- --template react-ts
cd my-app && npm install

# 2. Add Tailwind
npm install tailwindcss @tailwindcss/vite

# 3. Configure vite.config.ts
# Add tailwindcss plugin

# 4. Add @import "tailwindcss" to src/index.css

# 5. Add Prettier
npm install --save-dev prettier
echo '{}' > .prettierrc

# 6. Start dev server
npm run dev
```

---

## Documentation Links

**Vite:**
- Getting Started: https://vite.dev/guide/
- Config Reference: https://vite.dev/config/
- Troubleshooting: https://vite.dev/guide/troubleshooting.html

**Prettier:**
- Getting Started: https://prettier.io/docs/en/install.html
- Options: https://prettier.io/docs/en/options.html
- Integrations: https://prettier.io/docs/en/editors.html

**Tailwind CSS v4:**
- Installation: https://tailwindcss.com/docs/installation
- What's New: https://tailwindcss.com/blog/tailwindcss-v4
- Upgrade Guide: https://tailwindcss.com/docs/upgrade-guide
- Core Concepts: https://tailwindcss.com/docs/utility-first
