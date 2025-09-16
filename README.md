# Apple Search Ads Analytics Dashboard

This project is a comprehensive analytics dashboard for tracking Apple Search Ads performance, built as a frontend assignment. It features interactive charts, a detailed data table, and date-range filtering, all powered by React, Redux Toolkit, and Tailwind CSS.

This application implements the main dashboard page from the provided Figma design.

🔗 **Figma Design Reference:** [View Design](https://www.figma.com/design/HdQf17TQGkKEmYL5hbjc4T/Task?node-id=0-1&t=n6CGxFcDKV4mbeKK-1)

---

## 🚀 Live Demo

Check out the live deployed version of the dashboard:

➡️ **[Live Demo URL](https://[your-demo-link.vercel.app])**

---

## 📸 Preview

*(Replace this with an actual screenshot or GIF of your completed application)*

![Dashboard Preview](https://i.imgur.com/example.png)

---

## ✨ Features

* **Responsive Dashboard:** A fully responsive UI built with Tailwind CSS, matching the Figma design.
* **Key Metrics:** Displays crucial metrics (Impressions, Clicks, Spend, Revenue, etc.) in summary cards.
* **Interactive Chart:** A line chart (using **Recharts**) to visualize performance trends over time.
* **Data Table:** A comprehensive table (using **React Table**) showing detailed campaign data, including sorting and filtering.
* **Global State Management:** Uses **Redux Toolkit** to manage the global state, including:
    * Fetched campaign data
    * Current date range filter
    * Active filters for the table
* **Smooth Animations:** Subtle hover and load-in animations using **Framer Motion** to enhance user experience.
* **Date Filtering:** A custom date range picker component that filters the data displayed in the charts and table.

---

## 🛠️ Tech Stack

* **Frontend:** React 18+ (with Hooks)
* **State Management:** Redux Toolkit
* **Styling:** Tailwind CSS
* **Charts:** Recharts
* **Data Table:** React Table (TanStack Table v8)
* **Animations:** Framer Motion
* **Build Tool:** Vite (or Create React App)
* **Deployment:** Vercel / Netlify

---

## 🔧 Getting Started

To run this project locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/itsvishal24/appversal-react-deshboard.git]
    cd [appversal-react-deshboard]
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    ```

4.  Open [http://localhost:5173](http://localhost:5173) (or the port specified in your terminal) in your browser to see the application.