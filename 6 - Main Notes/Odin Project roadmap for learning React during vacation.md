

2026-12-06  10:21am

Tags: [[The Odin Project]], [[Coding]], [[Odin advice for capstone time crunch]]

---

Here is your complete, step-by-step master checklist starting from **CSS Grid** all the way through the end of the **React** course.

With your capstone starting in **January 2027**, everything non-essential has been stripped out. Stick strictly to this list to be ready in time.

---

### 1. Intermediate HTML & CSS (Finish by Dec 7) 

**DONE DEC 6**

**Goal:** Understand basic 2D layouts, skip the massive final project, and get into JavaScript immediately.

- **Introduction to Grid**
- **Creating a Grid**
- **Positioning Grid Elements** _(Skim this)_
- **Using Flexbox and Grid**
- _(Skip "Advanced Grid Properties" and skip "Project: Admin Dashboard")_

---

### 2. JavaScript Course (Dec 8 – Dec 18)

**DONE DEC 15**

**Goal:** Learn modern data structures, ES6 imports/exports, Git collaboration, and API fetching. Keep the 3 mini-projects very ugly and basic—just make the code work.

**Organizing Your JavaScript Code** (Dec 8-11)

- **Organizing Code with Objects**
- **Object Constructors**
- **Project: Library** _(Keep it ultra-simple)_
- **Factory Functions and the Module Pattern**
- **Project: Tic Tac Toe** _(Keep it ultra-simple)_
- **ES6 Modules** _(Critical for React)_
- **JSON** _(Critical for C# backend communication)_

**JavaScript in the Real World** (Dec 12)

- **Form Validation with JavaScript**

**Asynchronous JavaScript and APIs** (Dec 13-16)

- **Asynchronous Code**
- **Working with APIs**
- **Async and Await** _(Critical)_
- **Project: Weather App** _(Your main trial run for fetching API data)_

**Intermediate Git** (Dec 17-18)

- **A Deeper Look at Git** _(Skim this)_
- **Working with Remotes** _(Critical for GitHub)_
- **Using Git in the Real World** _(Critical for your team of 4)_

_(Skip everything else in JavaScript: Classes, npm, Webpack, Restaurant Page, Todo List, Linting, ECMAScript, all Testing lessons, all Computer Science/Algorithm lessons, and Battleship)._

---

### 3. React Course (Dec 19 – Dec 31)

**Goal:** Master modern functional components, state management, page routing, and connecting to external APIs.

**Introduction & Components** (Dec 15 – Dec 17)

- **Introduction To React**
- **Setting Up A React Environment** _(Choose **Vite**)_
- **React Components**
- **What Is JSX?**
- **Passing Data Between Components** _(Props)_
- **Rendering Techniques**
- **Keys In React**

**States And Effects** (Dec 18 – Dec 21)

- **Introduction To State**
- **More On State**
- **How To Deal With Side Effects** _(The `useEffect` hook)_

**The React Ecosystem** (Dec 22 – Dec 23)

- **React Router** _(For multi-page navigation)_
- **Fetching Data In React** _(Connecting to your teammate's ASP.NET API)_
- **Styling React Applications** _(Skim to pick a quick styling method)_

_(Skip everything else in React: CV Application, Memory Card, Class Based Components, Component Lifecycle Methods, all React Testing lessons, Shopping Cart, Context API, Reducing State, and Refs/Memoization)._

---

Your Updated Dec 15 – Dec 31 React Roadmap

**Phase 1: Core React & Hooks (Dec 15 – Dec 23)**

- Introduction & Components (Dec 15 – Dec 17)
- States And Effects (Dec 18 – Dec 21)
- The React Ecosystem (Dec 22 – Dec 23)

**Phase 2: Capstone Dress-Rehearsal App (Dec 24 – Dec 31)**

- **Multi-Page Navigation** (React Router): Set up 3 routes (`/`, `/items`, and `/items/:id`) with a shared navigation bar so you know how to switch pages without reloading.
    
- **Live API Fetching** (useEffect + fetch): Fetch real JSON data from a free mock REST API (like JSONPlaceholder or FakeStoreAPI) with loading and error states displayed on screen.
    
- **CRUD Forms & State** (useState + Props): Add a controlled form to create a new item, a search/filter bar, and a delete button that updates the list in state—mirroring exact C# ASP.NET endpoints (`GET`, `POST`, `DELETE`).