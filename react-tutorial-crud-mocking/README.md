# React Task Manager with Beeceptor CRUD

A React application demonstrating **Beeceptor's CRUD Mocking** feature. It provides a full task manager with persistent storage without any backend code.

## Prerequisites

1.  **Beeceptor Endpoint**: Create an endpoint at [Beeceptor](https://beeceptor.com) (e.g., `react-demo`).
2.  **CRUD Rule**:
    *   Create a new **CRUD Mock** rule.
    *   Set path to `/api/todos`.
    *   Save the rule.

## Quick Start

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Configure Endpoint**:
    *   Open `src/App.jsx`.
    *   Update the `BEECEPTOR_ENDPOINT` constant with your Beeceptor URL:
        ```javascript
        const BEECEPTOR_ENDPOINT = 'https://YOUR-ENDPOINT.proxy.beeceptor.com';
        ```

3.  **Run Application**:
    ```bash
    npm run dev
    ```

## Features

*   **Create**: Add new tasks (POST).
*   **Read**: List all tasks (GET).
*   **Update**: Toggle completion status (PUT).
*   **Delete**: Remove tasks (DELETE).
*   **Clear All**: Remove all tasks at once (Multiple DELETEs).
*   **Optimistic UI**: Immediate interface updates with rollback on error.
*   **No Proxy Required**: Direct communication with Beeceptor using CORS.

