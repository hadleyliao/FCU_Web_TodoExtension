# GEMINI.md

## Project Overview

This is a Vue 3 project named "todo-extension", likely intended to be a browser extension for managing tasks. It is built using Vite, a modern and fast build tool for web development. The project is set up with Single File Components (SFCs) and uses `<script setup>` syntax for better composition and readability.

The main application entry point is `src/main.js`, which mounts the root component `src/App.vue`. The project also includes `vite-plugin-vue-devtools` for an enhanced debugging experience.

## Building and Running

To get started with this project, follow these steps:

1.  **Install Dependencies:**
    ```sh
    npm install
    ```

2.  **Run in Development Mode:**
    This command will start a development server with hot-reloading.
    ```sh
    npm run dev
    ```

3.  **Build for Production:**
    This command will compile and minify the application for production.
    ```sh
    npm run build
    ```

4.  **Preview Production Build:**
    This command will serve the production build locally for previewing.
    ```sh
    npm run preview
    ```

## Development Conventions

*   **Component Style:** The project uses Vue 3's Single File Components (`.vue` files). The `<script setup>` syntax is used for a more concise and ergonomic component authoring experience.
*   **Directory Structure:**
    *   `src`: Contains the main application source code.
    *   `src/components`: Intended for reusable Vue components.
    *   `public`: For static assets that don't need to be processed by the build tool.
*   **Build Configuration:** The build process is configured in `vite.config.js`. It includes an alias `@` which points to the `src` directory for easier imports.
*   **IDE:** The `README.md` recommends using VSCode with the Volar extension for the best development experience with Vue 3.
