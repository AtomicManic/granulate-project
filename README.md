# Project README

This project is a full-stack web application designed to provide users with data-driven insights. It consists of a React-based frontend and a FastAPI backend.

## Technologies Used

### Backend
- **Framework**: FastAPI
- **Database**: MongoDB
- **ODM**: Beanie
- **Authentication**: JWT (JSON Web Tokens)

### Frontend
- **Framework**: React
- **Build Tool**: Vite
- **UI Library**: Chakra UI
- **HTTP Client**: Axios
- **Routing**: React Router

## Getting Started

### Backend Setup

1.  **Navigate to the backend directory:**
    ```bash
    cd backend
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\\Scripts\\activate`
    ```

3.  **Install dependencies:**
    Since there is no `requirements.txt` file, you will need to install the dependencies manually.
    ```bash
    pip install fastapi "uvicorn[standard]" beanie motor python-decouple pydantic pydantic-settings
    ```

4.  **Create a `.env` file:**
    In the `backend/app` directory, create a new file named `.env` and add the following environment variables. Replace the placeholder values with your actual configuration.
    ```
    JWT_SECRET_KEY=<your_jwt_secret_key>
    JWT_REFRESH_KEY=<your_jwt_refresh_key>
    MONGO_DB_NAME=<your_mongodb_database_name>
    MONGO_DB_CONN_URL=<your_mongodb_connection_string>
    ```

5.  **Run the backend server:**
    ```bash
    uvicorn app.app:app --reload
    ```
    The backend server will be running at `http://127.0.0.1:8000`.

### Frontend Setup

1.  **Navigate to the frontend directory:**
    ```bash
    cd frontend
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the frontend development server:**
    ```bash
    npm run dev
    ```
    The frontend development server will be running at `http://localhost:5173`.

## API Endpoints

The backend exposes the following API endpoints:

### Authentication (`/api/v1/auth`)

-   **POST /login**: Authenticates a user and returns a JWT token.
    -   **Request Body**: `application/x-www-form-urlencoded` with `username` and `password`.
    -   **Response**: `TokenSchema` with `access_token` and `refresh_token`.
-   **POST /refresh**: Refreshes a JWT token.
    -   **Request Body**: JSON with `refresh_token`.
    -   **Response**: `TokenSchema` with new `access_token` and `refresh_token`.
-   **GET /cookie**: Sets an anonymous user cookie.

### Users (`/api/v1/users`)

-   **POST /register**: Registers a new user.
    -   **Request Body**: `UserAuth` schema with `email` and `password`.
    -   **Response**: `UserOut` schema with user details.
-   **GET /me**: Retrieves the details of the currently logged-in user.
    -   **Authentication**: Requires a valid JWT token.
    -   **Response**: `UserOut` schema with user details.

### Requests (`/api/v1/requests`)

-   **POST /**: Saves a new insight request.
    -   **Query Parameters**: `id` (user ID or "invalid").
    -   **Request Body**: JSON data.
    -   **Response**: The created request object.
-   **GET /insights**: Retrieves insights for a specific user.
    -   **Query Parameters**: `id` (user ID).
    -   **Response**: A list of insights.

## Frontend Components

The frontend is built with a component-based architecture. Here's an overview of the main component directories and their roles:

### `/src/components/Auth`

This directory contains components related to user authentication.

-   `Login.jsx`: The user login form.
-   `Register.jsx`: The user registration form.
-   `AuthRoute.jsx`: A route guard that only allows authenticated users to access a route.
-   `PublicRoute.jsx`: A route guard that only allows unauthenticated users to access a route.

### `/src/components/general`

This directory contains general-purpose, reusable components used throughout the application.

-   `Navbar.jsx`: The main navigation bar.
-   `SliderComponent.jsx`: A reusable slider component.
-   `CloudDivider.jsx`: A decorative divider with a cloud theme.
-   `LogoutLoader.jsx`: A loader displayed during logout.

### `/src/components/insights`

This directory contains components for displaying and interacting with insights.

-   `UploadFile.jsx`: A component for uploading files to generate insights.
-   `InsightTable.jsx`: A table for displaying insight data.
-   `InsightsList.jsx`: A list of insights.
-   `VmInsight.jsx`: A component for displaying a specific VM insight.

### `/src/components/views`

This directory contains components that represent the main views or pages of the application.

-   `Home.jsx`: The home page of the application.
-   `Instructions.jsx`: A page with instructions for using the application.
-   `UploadFileView.jsx`: The view for uploading files.
-   `PrevInsightsList.jsx`: A view for displaying previous insights.
