# 📱 Phone Catalog (React Application)

A modern and high-performance gadget e-commerce store built with **React + TypeScript**. This project implements a full user interaction cycle: from product search and filtering to managing a shopping cart and finalizing an order.

## 🚀 Live Demo
👉 [View Project Live](https://dvoris923.github.io/react_phone-catalog-portfolio/)

---

## ✨ Key Features

* **Dynamic Catalog:** Browse products by categories (phones, tablets, accessories).
* **Advanced Filtering & Sorting:** Sort by price, release year, and name; includes pagination for seamless navigation.
* **Real-time Search:** Instant product lookup by title.
* **Product Details Page:** In-depth technical specifications, interactive image gallery, choice of variants (RAM, storage, color), and a "You may also like" recommendation block.
* **Favorites System:** Ability to save products to a wishlist (data persisted via `LocalStorage`).
* **Functional Shopping Cart:** Add/remove items, update quantities, and automatic total price calculation.
* **Dark/Light Mode:** Full support for dark and light UI themes.
* **Responsive Design:** Fully optimized for mobile, tablet, and desktop devices (**Mobile First** approach).

---

## 🛠 Tech Stack

* **Core:** React 18, TypeScript.
* **Routing:** React Router DOM (with Breadcrumbs support).
* **Styling:** SCSS (SASS) using **BEM** methodology and CSS Variables for theming.
* **State Management:** React Hooks (`useState`, `useEffect`, `useMemo`, `useCallback`) and Context API for global state (cart/favorites).
* **Data:** Fetch API for handling JSON data.
* **Build Tool:** Vite.
* **Deployment:** GitHub Pages.

---

## 📐 Architecture & Clean Code

* **Component-Based Architecture:** Divided into atomic UI components and large logical blocks.
* **Custom Hooks:** Implementation of custom hooks for logic reuse (e.g., `LocalStorage` management).
* **Type Safety:** Strict typing of all props and data structures using TypeScript interfaces.
* **Optimization:** Strategic use of `useMemo` and `useCallback` to prevent unnecessary re-renders and enhance performance.

---

## 📦 Local Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/username/react_phone-catalog-portfolio.git
    ```

2.  **Navigate to the project folder:**
    ```bash
    cd react_phone-catalog-portfolio
    ```

3.  **Install dependencies:**
    ```bash
    npm install
    ```

4.  **Run in development mode:**
    ```bash
    npm run start
    ```

---
