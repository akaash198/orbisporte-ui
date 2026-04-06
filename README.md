# Orbisporte-ui 🚀

Welcome to the frontend repository of **Orbisporte**, an AI-driven global trade automation and customs platform.

## 📦 Project Overview

Orbisporte-ui is a modern, high-performance web interface built with **React** and **Tailwind CSS**. It provides a seamless experience for managing Indian customs filings, trade documentation, and AI-powered automation.

### Key Technologies 🛠️
- **Framework**: [React](https://reactjs.org/) (v18.2.0)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) for utility-first design.
- **State Management**: Dual-architecture using [Redux Toolkit](https://redux-toolkit.js.org/) for persistent state and [Zustand](https://zustand-demo.pmnd.rs/) for lightweight global state.
- **Data Visualization**: [Recharts](https://recharts.org/) for analytics and trade dashboards.
- **Icons**: [Lucide React](https://lucide.dev/) for a clean, modern UI.
- **HTTP Client**: [Axios](https://axios-http.com/) for API communication.
- **Form Handling**: [React Hook Form](https://react-hook-form.com/) with [Zod](https://zod.dev/) validation.

---

## 🚀 Getting Started

### 1. Clone the Repository
Clone the repository using the following command:
```bash
git clone https://github.com/akaash198/orbisporte-ui.git
cd orbisporte-ui
```

### 2. Install Dependencies
Ensure you have [Node.js](https://nodejs.org/) installed, then run:
```bash
npm install
```

### 3. Connect with Backend 🔗
The frontend communicates with the Orbisporte backend API. You need to configure the API URL in your environment settings.

1.  Create a `.env` file in the root directory (or copy from `.env.example`):
    ```bash
    cp .env.example .env
    ```
2.  Edit `.env` and set the `REACT_APP_API_URL` to your running backend server:
    ```env
    REACT_APP_API_URL=http://localhost:8000
    ```

### 4. Run the Application
Start the development server:
```bash
npm start
```
The application will be available at `http://localhost:3000`.

---

## 📂 Codebase Analysis

### Directory Structure
- `src/components/`: Reusable UI components (Buttons, Badges, Modals, etc.).
- `src/styles/`: Theme definitions and global CSS configurations.
- `src/hooks/`: Custom React hooks for API calls and state logic.
- `src/store/`: Redux and Zustand store definitions.
- `src/auth/`: Authentication flow and secure routing.
- `public/`: Static assets and standard HTML entry point.

### Key Logic
- **API Integration**: Centralized Axios instances in `src/api/` (look for interceptors if authentication is required).
- **Responsive Design**: Utility-first styling ensures compatibility across desktops and tablets.
- **Mock Mode**: Includes a mock authentication bypass for UI-only exploration (useful for frontend designers).

---

## 🛠️ Contribution
Feel free to submit issues or pull requests. Please ensure your code follows the existing style and includes proper documentation.

---

**Developed by SPECTRA AI PTE. LTD., Singapore**
