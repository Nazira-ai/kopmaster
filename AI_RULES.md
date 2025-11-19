# AI Studio Application Rules

This document outlines the technical stack and specific guidelines for using libraries within this application. Adhering to these rules ensures consistency, maintainability, and optimal performance.

## Tech Stack Overview

*   **Frontend Framework:** React.js for building the user interface.
*   **Language:** TypeScript for type safety and improved code quality.
*   **Styling:** Tailwind CSS for utility-first styling, integrated via CDN.
*   **Build Tool:** Vite for fast development and optimized production builds.
*   **State Management:** React Context API (`AppContext`) for global state management.
*   **Routing:** Custom client-side routing implemented using `AppContext` to manage page navigation.
*   **Data Persistence:** A simulated backend using `localStorage` via `services/api.ts` and `services/database.ts`.
*   **Progressive Web App (PWA):** Basic PWA features are implemented with a Web Manifest and Service Worker for offline capabilities and installability.
*   **Icons:** Custom SVG components are used for all icons within the application.

## Library Usage Rules

To maintain a clean and efficient codebase, please follow these guidelines when introducing or modifying code:

*   **UI Components:**
    *   **Prioritize shadcn/ui:** For new UI elements, always prioritize using components from the `shadcn/ui` library. These components are pre-installed and should be imported and used directly.
    *   **Custom Components:** If a `shadcn/ui` component does not fit the specific design or functionality, or if a simpler, custom component is more appropriate, create a new component file in `src/components/` and style it exclusively with Tailwind CSS.
    *   **No Modification of shadcn/ui:** Do not modify the source files of `shadcn/ui` components. If customization is needed, create a new component that wraps or extends the `shadcn/ui` component.
*   **Styling:**
    *   **Tailwind CSS Only:** All styling must be done using Tailwind CSS utility classes. Avoid introducing other CSS frameworks, custom CSS files, or extensive inline styles. Inline styles are acceptable only for dynamic, computed style values.
*   **Routing:**
    *   **Existing Custom Router:** Continue to use the application's existing custom routing mechanism, which is managed by the `AppContext` (`currentPage`, `setCurrentPage`). Do not introduce `react-router-dom` or any other third-party routing libraries.
*   **State Management:**
    *   **AppContext for Global State:** Utilize the `AppContext` for any application-wide state.
    *   **React Hooks for Local State:** For component-specific state, use React's built-in `useState` and `useReducer` hooks.
*   **Data Handling:**
    *   **API Service Layer:** All interactions with data (fetching, saving, updating, deleting) must go through the `services/api.ts` module. This module acts as an abstraction layer for the local storage-based database (`services/database.ts`).
    *   **No Direct localStorage Access:** Do not directly access `localStorage` or the `db` object outside of the `services/api.ts` and `services/database.ts` files.
*   **Icons:**
    *   **Custom SVG Icons:** Use the custom SVG icon components defined in `components/Icons.tsx`. If a required icon is not available, add a new SVG component to this file. Do not introduce external icon libraries unless explicitly requested by the user.
*   **Dependencies:**
    *   **Minimal Additions:** Only add new npm packages if a core feature cannot be implemented using existing tools, `shadcn/ui` components, or standard React/TypeScript capabilities. Always use the `<dyad-add-dependency>` command for installation.
*   **File Structure:**
    *   **Maintain Consistency:** Adhere to the existing file structure: `src/pages/` for page components, `src/components/` for reusable UI components, `src/context/` for React Context definitions, `src/services/` for API and database logic, and `src/utils/` for utility functions. Directory names must be all lower-case.