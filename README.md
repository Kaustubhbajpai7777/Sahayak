# Sahayak - Backend

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

This repository contains the backend source code for the **Sahayak** project. "Sahayak" means helper or assistant, and this service provides the core API and business logic for the application.

It is built with Node.js and Express, designed to be scalable, secure, and easy to maintain.

## ✨ Features

*   **RESTful API:** A complete set of endpoints for interacting with application data.
*   **User Authentication:** Secure endpoints for user registration, login, and session management.
*   **Middleware Integration:** Utilizes various Express middleware for handling requests, parsing bodies, and managing cookies.
*   **Structured & Scalable:** Organized code structure to make it easy to add new features.

## 🛠️ Tech Stack

*   **Backend:** Node.js, Express.js
*   **Testing:** Mocha, Supertest
*   **Linting:** ESLint

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You need to have [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com/) installed on your machine.

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/sahayak-backend-main.git
    cd sahayak-backend-main
    ```

2.  **Install dependencies:**
    ```sh
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env` file in the root of the project and add the necessary environment variables.
    ```
    PORT=3000
    DATABASE_URL=your_database_connection_string
    SECRET_KEY=your_secret_key
    ```

### Running the Application

*   **Development Mode:**
    This command will start the server with live-reloading, which is great for development.
    ```sh
    npm run dev
    ```

*   **Production Mode:**
    This command will start the server in production mode.
    ```sh
    npm start
    ```

### Running Tests

To run the automated tests for the application, use the following command:
```sh
npm test
