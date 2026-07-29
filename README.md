# 🦸‍♂️ DeadLock Hero
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#%E2%80%8D%EF%B8%8F-deadlock-hero)
**DeadLock Hero** is a comprehensive, interactive educational web application designed to simulate and visualize operating system deadlock scenarios. It simplifies complex OS concepts like the Banker's Algorithm and Resource Allocation Graphs (RAG) by providing an engaging, real-time client-side analysis tool.

Whether you're a student learning about operating systems or an instructor demonstrating deadlocks, this tool provides a modern, intuitive, and highly visual way to understand resource allocation and process management.

---

## ✨ Features
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#-features)

- **🧠 Real-Time Deadlock Detection:** Instantly analyze resource allocation states to detect potential deadlock conditions and safe sequences.
- **⚡ Quick Mode (Algorithms):** Rapidly execute and step through classic deadlock algorithms like the **Banker's Algorithm** and **Resource Allocation Graphs (RAG)** to see how systems maintain safe states.
- **📊 Smart Mode (Visualizations):** Dive deep into resource utilization analysis with interactive charts and node-based visual graphs.
- **📚 Integrated Learning Center:** Built-in educational content and definitions to help users understand the underlying theory behind deadlocks, mutual exclusion, hold and wait, no preemption, and circular wait.
- **🎨 Modern & Responsive UI:** A beautifully crafted interface using Tailwind CSS and Framer Motion, featuring smooth micro-animations, toast notifications, and responsive layouts that work across devices.

---

## 🛠️ Tech Stack
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#%EF%B8%8F-tech-stack)
DeadLock Hero is built with modern web technologies:

- **Frontend Framework:** React 19 (using Vite for fast builds)
- **Styling:** Tailwind CSS (v4)
- **Animations:** Framer Motion
- **Visualizations & Charts:**
	- `recharts` for data visualization and resource usage charts.
	- `@xyflow/react` (React Flow) for interactive node-based resource allocation graphs.
- **Routing:** React Router DOM
- **Icons & Notifications:** React Icons, React Hot Toast
- **Linter:** Oxlint for ultra-fast code linting

---

## 🚀 Getting Started
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#-getting-started)
Follow these steps to run the project locally on your machine.

### Prerequisites
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#prerequisites)
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation
[](https://github.com/shuv0gg/AI-FITMATE/blob/main/README.md#installation)

1. **Clone the repository:**
```
git clone https://github.com/rafidahm/Deadlock-Hero.git
cd Deadlock-Hero
```

2. **Install dependencies:**
```
npm install
```

3. **Run the development server:**
```
npm run dev
```

4. **Build for production:**
```
npm run build
```

5. **Preview production build locally:**
```
npm run preview
```

**Project structure**

```
index.html
package.json
vite.config.js
public/
src/
	assets/            # static images and icons
	components/        # shared UI components (Layout, Sidebar, UI elements)
	context/           # React context providers
	pages/             # route pages (Dashboard, Modes, LearningCenter)
		visual-scenarios/ # scenario-specific pages
	utils/             # helper modules and algorithms
	App.jsx
	main.jsx
	App.css
	index.css
README.md
```

Key files and folders:
- `src/components` : Reusable UI pieces used across pages.
- `src/pages` : Top-level route components representing app screens.
- `src/context` : Global state and providers.
- `src/utils/algorithms.js` : Core algorithms (Banker's Algorithm, detection logic).

Notes & recommendations
- Keep presentational components in `components/` and page-specific implementations in `pages/`.
- Place assets such as images and static SVGs in `src/assets` or `public` when they must be served directly.

Contributing

1. Create a branch: `git checkout -b feat/your-feature`
2. Commit changes: `git commit -m "feat: description"`
3. Push and open a PR.

License

This project is open source. Add your license file if needed.