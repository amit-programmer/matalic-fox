
# 🦊 Matalic Fox – React + Vite Progressive Web App (PWA)

This project is a **Progressive Web App (PWA)** built using **React** and **Vite**, enhanced with the **Vite PWA Plugin** to support offline usage, caching, and installable app features.  
It serves as a boilerplate for building fast, reliable, and installable web apps.

---

## 🚀 Features

- ⚡ Built with **Vite** for fast development and builds.  
- ⚛️ **React 19** with strict mode enabled.  
- 📱 **Progressive Web App (PWA)** ready with manifest and caching support.  
- 🔄 Auto service worker updates.  
- 🎨 Custom icons and theme color for mobile installation.  
- 🧠 Hot Module Replacement (HMR) for instant changes during development.



## 🧩 Folder & File Structure


```
pwa/
├── public/
│ └── icons/ # All PWA icons (48x48 to 512x512)
│
├── src/
│ ├── App.jsx # Main React component (UI logic)
│ ├── main.jsx # Root React entry file, registers PWA
│ ├── assets/ # Static assets (React & Vite logos)
│ ├── App.css # Component-level styling
│ └── index.css # Global styles
│
├── vite.config.js # Vite configuration + PWA plugin setup
├── package.json # Project dependencies & scripts
└── README.md # Documentation
```

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/amit-programmer/matalic-fox.git
cd matalic-fox
````

### 2️⃣ Install Dependencies

Make sure you have **Node.js (>=18)** installed.
Then, install all required packages:

```bash
npm install
```

### 3️⃣ Run the Development Server

Start the app in development mode with HMR:

```bash
npm run dev
```

The app will be available at:

```
http://localhost:5173
```

### 4️⃣ Build for Production

Generate an optimized production build:

```bash
npm run build
```

### 5️⃣ Preview the Build

To locally preview your production build:

```bash
npm run preview
```

---

## 🧱 Installed Packages

| Package                  | Purpose                                            |
| ------------------------ | -------------------------------------------------- |
| **react**                | Core UI library for building components.           |
| **react-dom**            | DOM rendering for React components.                |
| **vite**                 | Fast bundler and dev server.                       |
| **@vitejs/plugin-react** | Enables React Fast Refresh in Vite.                |
| **vite-plugin-pwa**      | Adds PWA capabilities (manifest + service worker). |
| **eslint** & plugins     | For linting and code quality checks.               |

---

## 📦 Key Configuration Files

### 🧰 `vite.config.js`

Configures Vite and enables the **VitePWA plugin**.
Defines:

* PWA manifest details (name, short_name, theme_color, etc.)
* App icons (48x48 to 512x512)
* Caching strategy (`CacheFirst`)
* Auto service worker registration

### ⚛️ `main.jsx`

* Renders the `<App />` component into the DOM.
* Registers the service worker for PWA features via:

  ```js
  import { registerSW } from 'virtual:pwa-register'
  registerSW()
  ```

### 🖥️ `App.jsx`

* Main React component displaying the app UI.
* Contains a demo counter and links to React and Vite.

---

## 📲 PWA Information

This app can be **installed on your device** (mobile or desktop) and will work **offline** once cached.

**Manifest Details:**

* **Name:** Matalic Fox
* **Short Name:** fox
* **Theme Color:** `#e72b2bff`
* **Display Mode:** `standalone`
* **Start URL:** `.`
* **Icons:** Multiple sizes for various devices (48x48 → 512x512)

---

## 🧠 Tips & Best Practices

* Always run `npm run build` before deployment to generate the latest service worker.
* When updating app assets, clear browser cache or increment version to avoid stale cache.
* You can test your PWA capabilities using **Lighthouse** in Chrome DevTools.

---

## 🌍 Deployment

You can deploy this project easily on:

* **Netlify**
* **Vercel**
* **GitHub Pages**
* **Firebase Hosting**

Make sure to serve the `dist` folder after building.

---

## 🧑‍💻 Author

**amit-programmer**
🌐 GitHub: [amit-programmer](https://github.com/amit-programmer)
💬 Project: *Matalic Fox PWA*

