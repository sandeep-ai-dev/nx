
# Nx Monorepo with Vue.js + TailwindCSS

This is a small demo project showing how to use **Nx** to manage a **monorepo** with multiple applications and libraries, styled with **TailwindCSS**.

---

## 🚀 What is Nx?
- **Nx** is a powerful build system for monorepos.
- It helps you manage multiple apps and libraries in one repository.
- Provides fast builds, dependency graph, and code generation.
- Works with React, Angular, Vue, Node.js, and many other frameworks.

---

## 📂 Project Structure
```

nx-tailwind-monorepo/
├── apps/
│   ├── web/        # Vue.js + TailwindCSS app
│   └── api/        # Example backend (Node/Express)
├── libs/
│   └── ui/         # Shared UI components (with TailwindCSS)
├── tools/          # Custom scripts (if needed)
└── nx.json         # Nx workspace config

````

---

## 🛠️ Tech Stack
- **Nx** (Monorepo & build system)
- **Vue.js** (Frontend)
- **TailwindCSS** (Styling)
- **Express (optional)** for backend API
- **TypeScript**

---

## 📦 Installation & Setup

### 1. Create an Nx Workspace
```sh
npx create-nx-workspace@latest nx-tailwind-monorepo
cd nx-tailwind-monorepo
````

Choose:

* `empty` (manually configure apps & libs)

---

### 2. Add Vue Plugin

```sh
npm install -D @nx/vue
```

---

### 3. Generate a Vue App

```sh
npx nx generate @nx/vue:app web
```

---

### 4. Install TailwindCSS

Inside the Vue app (`apps/web`):

```sh
cd apps/web
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Update **tailwind.config.js**:

```js
module.exports = {
  content: [
    './index.html',
    './src/**/*.{vue,js,ts,jsx,tsx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Update **src/main.ts**:

```ts
import { createApp } from 'vue'
import App from './App.vue'
import './index.css'

createApp(App).mount('#app')
```

Add **index.css**:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

### 5. Generate a Shared UI Library

```sh
npx nx generate @nx/vue:library ui
```

You can now create Vue components inside `libs/ui` and import them into your web app.

---

### 6. Run the Web App

```sh
npx nx serve web
```

---

### 7. Run the API (Optional)

If you add a Node/Express app:

```sh
npx nx generate @nx/express:app api
npx nx serve api
```

---

### 8. View Dependency Graph

```sh
npx nx graph
```

---

## 🎨 Example Tailwind Component

`libs/ui/src/lib/Button.vue`

```vue
<template>
  <button class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
    <slot />
  </button>
</template>
```

Use it in `apps/web/src/App.vue`:

```vue
<script setup lang="ts">
import Button from '@nx-tailwind-monorepo/ui'
</script>

<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold mb-4">Hello Nx + Vue + Tailwind!</h1>
    <Button>Click Me</Button>
  </div>
</template>
```

---

## 📖 Nx Useful Commands

* Run web app:

  ```sh
  npx nx serve web
  ```
* Run backend API:

  ```sh
  npx nx serve api
  ```
* Generate new app:

  ```sh
  npx nx generate @nx/vue:app my-app
  ```
* Generate new lib:

  ```sh
  npx nx generate @nx/vue:library my-lib
  ```
* Show dependency graph:

  ```sh
  npx nx graph
  ```

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes
4. Open a pull request

---

## 📜 License

This project is licensed under the **MIT License**.

```