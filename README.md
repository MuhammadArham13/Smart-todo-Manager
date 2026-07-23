# Smart Todo Manager

A simple, fast todo app built with React + Vite — no backend, tasks are saved in your browser.

🔗 Live: https://smart-todo-manager-sandy.vercel.app/
📦 Repo: https://github.com/MuhammadArham13/Smart-todo-Manager

## Features

- Add, edit, delete, and complete tasks
- Search and filter (All / Pending / Completed)
- Task stats + clear completed
- Light/Dark theme toggle
- Auto-saves to localStorage

## Getting Started

\`\`\`bash
npm install
npm run dev
\`\`\`

Build for production:

\`\`\`bash
npm run build
\`\`\`

## Tech Stack

React 18 · Vite · useReducer + useContext for state · localStorage for persistence

## Project Structure

\`\`\`
src/
  components/   Navbar, TodoForm, SearchBar, FilterButtons, TodoList, TodoItem, Stats
  context/      ThemeContext (light/dark mode)
  reducer/      todoReducer (all todo state logic)
\`\`\`
