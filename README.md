React Drag and Drop To-Do List

A simple React to-do list application that demonstrates drag-and-drop functionality using 'dnd-kit'. Users can add tasks and reorder them using mouse, touch, or keyboard controls.


## Features

- Add new tasks to the list
- Drag and drop tasks to reorder them
- Touch support for mobile devices
- Lightweight and performant drag-and-drop implementation

---


## Technologies Used

- React
- dnd-kit
  - @dnd-kit/core
  - @dnd-kit/sortable
  - @dnd-kit/utilities

---

## Usage

- Add Tasks: Use the input field and the "Add" button to create new tasks.
- Reorder Tasks: Drag and drop tasks to change their position in the list.
- Mobile Support: Long-press and drag tasks on touch-enabled devices.
- Keyboard Controls: Select a task and use keyboard commands to reorder it.








# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is currently not compatible with SWC. See [this issue](https://github.com/vitejs/vite-plugin-react/issues/428) for tracking the progress.

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
