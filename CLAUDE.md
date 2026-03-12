# my-hackmd-project

可以快速從網頁上和 ChatGPT 裡截取訊息做成筆記的 Chrome 瀏覽器擴充套件。

This project is designed to be developed with AI coding agents such as Claude Code.

---

# Core Principles

1. Follow modular architecture.
2. Avoid unnecessary dependencies.
3. Prefer simple and maintainable code.
4. Each module should have a single responsibility.
5. Files should generally stay under 300 lines.
6. Do not modify code unless explicitly requested. Stop at providing suggestions or step-by-step guidance.

---

# Technology Stack

**Project Type**
Browser Extension

**Language**
TypeScript

**Framework**
Vue 3 + Vite

**UI Library**
Ant Design Vue

**CSS**
Tailwind CSS + SCSS

**Storage**
chrome.storage.local (user settings & cache), HackMD API (note sync)

**Testing**
Vitest (unit tests)

---

# Commands

- **Install deps**: `npm install`
- **Run**: `npm run dev`
- **Test**: `npm run test`
- **Build**: `npm run build`
