#  Green-cart 

A modern **grocery delivery web app** built with the **MERN stack** (MongoDB, Express, React, Node.js).  
This repository contains the **client** side — a responsive grocery e-commerce UI powered by **Vite 6**, **React 19**, **Tailwind CSS v4**, and **React Router 7**.  
Global state is managed via the Context API, with mock product and order data included for demonstration.

---

## Hands-on MERN Experience

This project showcases full-stack proficiency with the **MERN stack**:
- **MongoDB** – Used for data modeling and persistence (server-side).
- **Express.js** – REST API foundation for backend routes and business logic.
- **React 19 (Vite)** – Frontend rendering, routing, and dynamic UI.
- **Node.js** – Runtime powering the server and build tooling.

I developed and integrated both **frontend and backend** components for seamless data flow, authentication handling, and real-time UI updates.

---

## 🧱 Tech Stack

**Frontend:**
- ⚡ Vite 6 + React 19
- 🎨 Tailwind CSS v4
- 🧭 React Router 7
- 🧰 ESLint 9 with React Hooks and Refresh rules

**Backend (MERN Ready):**
- 🗃️ MongoDB Atlas (for future data integration)
- 🌐 Express.js + Node.js API
- 🔐 JWT Authentication (planned)

---

## 📂 Project Structure

./
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
└── src/
├── main.jsx # App bootstrap, wraps App with BrowserRouter + Context
├── App.jsx # Root component, renders Navbar and routes
├── index.css # Tailwind v4 custom theme tokens
├── context/
│ └── appContext.jsx # Global context provider
├── components/
│ └── Navbar.jsx # Navigation bar with routes
└── assets/
└── assets.js # Icons, categories, mock products/orders


---

## 🧩 How It Works

- **App mount & providers:**  
  `main.jsx` wraps `<App />` with `BrowserRouter` and `AppContextProvider`.

- **Routing:**  
  Uses `react-router-dom` for pages like `/`, `/products`, `/orders`.

- **Global context:**  
  `useAppContext()` exposes key state and methods:  
  `user`, `setUser`, `navigate`, `isSeller`, `setIsSeller`, `showUserLogin`.

- **Styling:**  
  Tailwind CSS with theme tokens defined in `index.css`.

---

## ⚙️ Getting Started

### Install dependencies
```bash
npm install


