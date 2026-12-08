# 🎨 Vizora — AI-Powered Image Generation & Visualization Platform

Vizora is an AI-powered image generation and visualization web application that provides users with an interactive platform for creating and exploring visual content.

Built using React, TypeScript, and Puter.js, the application integrates AI image-generation capabilities with a modern frontend interface. It uses reusable components and dynamic routing to organize the application's main interface and visualization experiences.

---

## 🚀 Live Demo

- **GitHub Repository:** [Vizora](https://github.com/clickBait-404/Vizora)
- **Live Application:** Coming Soon

## ✨ Key Features

### 🖼️ Image Upload
- Upload images through the application interface.
- Handle image input for AI-powered operations.
- Provide an interactive upload experience.

### 🤖 AI Image Generation
- Integrates Puter.js for AI-powered image generation.
- Accepts text prompts for generating visual content.
- Processes generation requests through a dedicated AI action module.
- Displays generated image results through the application interface.

### 🎨 Image Visualization
- Dedicated visualization page for individual projects.
- Dynamic routing using project identifiers.
- Separate interface for working with visual content.

### ⚡ Application Architecture
- Reusable React components.
- TypeScript-based application development.
- Organized application logic and utility functions.
- Separate modules for AI operations and Puter.js integration.

### ☁️ Puter.js Integration
- Integrates Puter.js services into the application.
- Uses Puter AI capabilities for image-generation operations.
- Includes dedicated modules for Puter-related operations and hosting functionality.

---

## 🛠️ Tech Stack

### Languages
- **TypeScript** — Type-safe application development.
- **JavaScript (ES6+)** — Application logic and scripting.

### Frontend
- **React** — Component-based user interface.
- **React Router** — Application routing and navigation.
- **Tailwind CSS** — Utility-first styling.
- **Vite** — Development server and build tooling.

### AI Integration
- **Puter.js** — Integration with AI image-generation functionality.
- **Puter AI** — Image generation through the `puter.ai.txt2img()` interface.

### Development & Deployment
- **Docker** — Containerization configuration.
- **Git & GitHub** — Version control and source code management.

---
## 🏗️ Architecture Overview

Vizora follows a component-based frontend architecture where React manages the user interface, React Router handles application navigation, and Puter.js provides integration with AI image-generation services.

### Application Flow

```text
                       USER
                         |
                         v
                  React Frontend
                         |
                         v
                   React Router
                         |
              +----------+----------+
              |                     |
              v                     v
           Home Page           Visualizer Page
              |
              v
         Image Upload
              |
              v
       User Prompt Input
              |
              v
         AI Action Layer
              |
              v
           Puter.js
              |
              v
       Puter AI Service
              |
              v
       Generated Image
              |
              v
       Frontend Display
```

### Main Components

- **Frontend:** React components handle user interactions, image uploads, and the application's user interface.
- **Routing:** React Router manages navigation between the home page and dynamic visualization routes.
- **AI Integration:** The AI action module handles requests for AI-powered image generation.
- **Puter.js Integration:** Provides access to Puter services used by the application.
- **Utilities:** Shared constants and helper functions support reusable application functionality.

The modular architecture separates UI components, routing, and external service integrations, making the application easier to maintain and extend.

## 📁 Project Structure

```text
Vizora/
│
├── app/
│   │
│   ├── components/                 # Reusable UI components
│   │   ├── ui/
│   │   │   └── Button.tsx
│   │   ├── Navbar.tsx
│   │   └── Upload.tsx
│   │
│   ├── lib/                        # Application logic and integrations
│   │   ├── ai.action.ts            # AI image-generation operations
│   │   ├── constants.ts            # Application constants
│   │   ├── puter.action.ts         # Puter.js integration
│   │   ├── puter.hosting.ts        # Puter hosting functionality
│   │   ├── puter.worker.js         # Worker-related functionality
│   │   └── utils.ts                # Helper functions
│   │
│   ├── routes/                     # Application routes
│   │   ├── home.tsx                # Main application page
│   │   └── visualizer.$id.tsx      # Dynamic visualization route
│   │
│   ├── root.tsx                    # Root application layout
│   └── routes.ts                   # Route configuration
│
├── public/                         # Static assets
├── Dockerfile                      # Docker configuration
├── package.json                    # Project dependencies and scripts
├── package-lock.json
├── react-router.config.ts          # React Router configuration
├── tsconfig.json                   # TypeScript configuration
├── vite.config.ts                  # Vite configuration
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/clickBait-404/Vizora.git
cd Vizora
```

### 2. Install Dependencies

```bash
npm ci
```

Alternatively:

```bash
npm install
```

### 3. Configure Environment Variables

The basic local development setup does not require a separate `.env` file or manually configured AI API keys.

Puter.js handles the AI service integration.

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open the Application

Visit the following URL in your browser:

```text
http://localhost:5173
```

---

## 📚 Documentation

- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [React Router Documentation](https://reactrouter.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vite Documentation](https://vite.dev/guide/)
- [Puter.js Documentation](https://docs.puter.com/)
- [Docker Documentation](https://docs.docker.com/)

---

## 👨‍💻 Author

**Himanshu Yadav**

- GitHub: [clickBait-404](https://github.com/clickBait-404)

---
