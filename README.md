# Vizora

**Vizora** is a web-based visualizer application built with modern frontend technologies and Puter.js integration. It provides an interactive interface for working with visual content.

---

## 🚀 Tech Stack

### Frontend
- React
- TypeScript
- Tailwind CSS
- React Router

### AI Integration
- Puter.js
- AI Action Layer

### Development Tools
- Vite
- Docker
- Git & GitHub

---

## ✨ Key Features

### 🎨 Interactive Visualizer
- Dedicated visualizer interface.
- Dynamic visualizer routes.
- Organized and reusable UI components.

### 🤖 AI Integration
- Integrates Puter.js for AI-related application functionality.
- Uses a dedicated AI action module to manage AI operations.
- Separates AI-related logic from the main UI components.

### ⚡ Modern Frontend Architecture
- Component-based React architecture.
- Client-side routing with React Router.
- Reusable components for maintainable development.
- Responsive styling with Tailwind CSS.

---

## 🏗️ Architecture Overview

```text
                 VIZORA
                    |
             React Frontend
                    |
               React Router
                    |
          +---------+---------+
          |                   |
       Home Page        Visualizer Page
          |                   |
          +---------+---------+
                    |
              AI Action Layer
                    |
                 Puter.js
                    |
              Puter Services
                    |
             Application UI
```

### Main Components

| Component | Responsibility |
|---|---|
| Home Page | Main application interface |
| Visualizer Page | Displays the visualizer interface |
| Navbar | Application navigation |
| Upload Component | Handles the upload interface |
| Button Component | Reusable button UI |
| AI Action Module | Manages AI-related operations |
| Puter Integration | Connects application functionality with Puter.js |

---

## 📂 Project Structure

```text
Vizora/
│
├── app/
│   ├── components/
│   │   ├── Button.tsx
│   │   ├── Navbar.tsx
│   │   └── Upload.tsx
│   │
│   ├── routes/
│   │   ├── home.tsx
│   │   └── visualizer.$id.tsx
│   │
│   ├── root.tsx
│   └── routes.ts
│
├── lib/
│   ├── ai.action.ts
│   ├── puter.action.ts
│   ├── puter.hosting.ts
│   └── puter.worker.js
│
├── public/
├── .gitignore
├── Dockerfile
├── package.json
├── vite.config.ts
├── react-router.config.ts
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/clickBait-404/Vizora.git
```

### 2. Navigate to the Project

```bash
cd Vizora
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open in Browser

Visit:

```text
http://localhost:5173
```

---

## 📌 Development

The project follows a modular structure that separates UI components, application routes, and AI-related logic.

This separation helps keep the codebase organized and makes individual modules easier to maintain and extend.

---

## 👨‍💻 Author

**Himanshu Yadav**

- GitHub: [clickBait-404](https://github.com/clickBait-404)

---

## 📄 License

This project is available for educational and development purposes.