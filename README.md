# 📝 Redux Toolkit Todo App

A modern **Todo Application** built with **React**, **Redux Toolkit**, **React Redux**, and **Tailwind CSS**. This project demonstrates how to manage global state using Redux Toolkit by implementing features like adding and removing todos.

---

## 🚀 Features

* ✅ Add new todos
* 🗑️ Delete existing todos
* ⚡ Global state management with Redux Toolkit
* 🎯 React Hooks (`useState`, `useDispatch`, `useSelector`)
* 🎨 Responsive UI with Tailwind CSS
* 📦 Clean and scalable project structure

---

## 🛠️ Tech Stack

* **React**
* **Redux Toolkit**
* **React Redux**
* **Tailwind CSS**
* **Vite**
* **JavaScript (ES6+)**

---

## 📂 Project Structure

```text
src/
│
├── app/
│   └── store.js
│
├── features/
│   └── TodoSlice.js
│
├── components/
│   ├── AddTodo.jsx
│   └── Todos.jsx
│
├── App.jsx
├── main.jsx
└── index.css
```

---

## 📸 Application Workflow

```text
User Types Todo
        │
        ▼
Click "Add Todo"
        │
        ▼
dispatch(addTodo())
        │
        ▼
Redux Store Updates
        │
        ▼
Todos Component Re-renders
        │
        ▼
Updated Todo List Displayed
```

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone  https://github.com/gawaliabhijeet-cell/Todo-app_2.git
```

### 2. Navigate to the Project Folder

```bash
cd redux-toolkit-todo
```

### 3. Install Dependencies

```bash
npm install vite
```
### 4. Redux Toolkit
```bash
npm install @reduxjs/toolkit
npm install react-redux
```

### 5 Start the Development Server

```bash
npm run dev
```

---

## 🧠 Redux Toolkit Concepts Used

* `configureStore()`
* `createSlice()`
* `useDispatch()`
* `useSelector()`
* Action Creators
* Reducers
* Initial State
* Global State Management
* Immutable State Updates with Immer
* `nanoid()` for Unique IDs

---

## 📷 Screenshots

Add screenshots of your application inside a `screenshots` folder and display them here.

![project screenshot](./screenshot/one.png)

---

## 🎯 Future Improvements

* ✏️ Edit existing todos
* ✔️ Mark todos as completed
* 🔍 Search todos
* 📂 Filter (All, Active, Completed)
* 💾 Save todos using Local Storage
* 🌙 Dark/Light Mode
* 📱 Improved mobile responsiveness
* ☁️ Backend integration (Appwrite, Firebase, or Node.js)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 👨‍💻 Author

**Abhijeet Gawali**

* Frontend Developer
* React Developer
* JavaScript Enthusiast

Feel free to connect and share feedback.

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. It helps others discover the project and motivates further development.

---
