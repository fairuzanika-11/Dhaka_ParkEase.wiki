# Coding Standards for Dhaka ParkEase (Web)

This document outlines the coding standards and best practices for the project. Following these guidelines will ensure our codebase is clean, consistent, and easy for all team members to understand and maintain.

***

> ### **Core Principles**
> *   **Readability is Paramount:** Write code for humans first, computers second.
> *   **Keep It Simple (KIS):** Prefer simple, straightforward solutions over complex ones.
> *   **Don't Repeat Yourself (DRY):** Reuse code where possible. Create utility functions for common logic.
> *   **Consistency:** Strive for consistency in naming, formatting, and architecture across the entire project.

---

## Project Structure

We will adopt a standard monorepo structure with a `client` and `server` directory to keep the frontend and backend codebases separate but co-located.

```bash
/daka-parkease
|-- /client           # React Frontend
|   |-- /public
|   |-- /src
|   |   |-- /api          # Centralized Axios calls
|   |   |-- /assets       # Images, fonts, etc.
|   |   |-- /components   # Reusable UI components (e.g., Button.jsx)
|   |   |-- /hooks        # Custom React hooks (e.g., useAuth.js)
|   |   |-- /pages        # Main page components (e.g., HomePage.jsx)
|   |   |-- /utils        # Utility functions (e.g., formatters, validators)
|   |   |-- App.jsx
|   |   |-- index.js
|   |-- package.json
|   |-- tailwind.config.js
|
|-- /server           # Node.js/Express Backend
|   |-- /config         # Database connection, environment variables
|   |-- /controllers    # Logic for handling requests (e.g., authController.js)
|   |-- /middleware     # Express middleware (e.g., authMiddleware.js)
|   |-- /models         # Mongoose database schemas (e.g., User.js)
|   |-- /routes         # API route definitions (e.g., authRoutes.js)
|   |-- .env            # Environment variables (NEVER commit this file)
|   |-- server.js       # Main server entry point
|   |-- package.json
|
|-- .gitignore
|-- README.md

## 1. Getting Started: Local Development Setup

This guide provides step-by-step instructions for setting up the project on your local machine.

### **Prerequisites**
Before you begin, ensure you have the following software installed:
*   **Node.js:** Version `16.x` or higher. ([Download here](https://nodejs.org/))
*   **npm:** (Comes bundled with Node.js)
*   **Git:** ([Download here](https://git-scm.com/))
*   **MongoDB:** A local installation or a free cloud instance from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
*   **VS Code:** (Recommended) with the `ESLint` and `Prettier` extensions installed.

### **Installation & Setup**

#### **Step 1: Clone the Repository**
Open your terminal and clone the project from GitHub:
```bash
git clone <your-repository-url>
cd daka-parkease```

#### **Step 2: Backend Setup (`/server`)**
1.  Navigate to the server directory: `cd server`
2.  Install dependencies: `npm install`
3.  Create the environment file `.env` in the `/server` directory. Use `.env.example` as a template and fill in your values.
    ```env
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=a_very_strong_and_secret_key
    PORT=5000
    ```
4.  Start the backend server: `npm run dev`

#### **Step 3: Frontend Setup (`/client`)**
Open a **new terminal window**.
1.  Navigate to the client directory: `cd client`
2.  Install dependencies: `npm install`
3.  Start the frontend development server: `npm start`

Your setup is complete when the backend is running on port 5000 and the frontend is running on port 3000 in your browser.

---

## 2. Universal Coding Principles

These are the core philosophies that guide how we write code.

### Naming Conventions
*   **Be Descriptive:** Names must reveal intent.
    > **Good:** `calculateParkingDuration()`, `userHasActiveBooking`
    > **Bad:** `calcTime()`, `flag`
*   **Be Consistent:** We will adhere to the following casing conventions:
    *   **`PascalCase`** for Classes and React Components (e.g., `ParkingLot`, `UserCard`).
    *   **`camelCase`** for variables and functions (e.g., `findAvailableSpot`).
    *   **`SCREAMING_SNAKE_CASE`** for constants (e.g., `MAX_PARKING_CAPACITY`).
*   **Language:** Use **English** for all variable names, function names, and comments.

### Comments and Documentation
*   **Explain "Why," Not "What":** Good code is self-documenting. Comments should explain *why* a complex decision was made.
    > **Bad:** `// increment count by 1` -> `count++;`
    > **Good:** `// We add a 5-minute buffer to allow users to exit the garage.` -> `exitTime.addMinutes(5);`
*   **Function/Method Headers:** Major functions or API endpoints should have a comment block explaining their purpose, parameters, and return values.

### Core Software Design Principles
*   **DRY (Don't Repeat Yourself):** If you see the same block of code twice, abstract it into a reusable function or component.
*   **KISS (Keep It Simple, Stupid):** Favor simple, readable code over clever one-liners.

### File Organization
*   We will **group files by feature**. This keeps related code together.
    > **Example Structure:**
    > `/user` -> `user.controller.js`, `user.model.js`, `user.routes.js`
    > `/parking` -> `parking.controller.js`, `ParkingCard.jsx`

---

## 3. Automation: Enforcing the Standards

We will use tools to automatically enforce style and find errors.

### Linters (Find Errors & Bad Practices)
*   **JavaScript/TypeScript:** Use **ESLint** with the **Airbnb Style Guide** configuration to find potential bugs and enforce best practices.

### Formatters (Fix Style Automatically)
*   **JavaScript/HTML/CSS/JSON:** Use **Prettier**. All team members must configure their editor to **"Format on Save"**.

### EditorConfig
A `.editorconfig` file in the project root will ensure basic formatting consistency across all editors and operating systems.

---

## 4. Workflow & Collaboration Standards

This section defines how we work together as a team.

### Git Branching & PR Workflow

#### **The Core Strategy: GitHub Flow**
*   The `develop` branch is our main development branch and should always be stable.
*   The `main` branch is for production-ready releases only.
*   **Direct pushes to `develop` or `main` are strictly forbidden.**

#### **The Step-by-Step Process**
1.  **Start a New Task:**
    *   Always pull the latest `develop` branch: `git checkout develop && git pull origin develop`.
    *   Create a new, descriptive feature branch: `git checkout -b feature/user-login-ui`.

2.  **Do Your Work:**
    *   Make all code changes on your new branch.
    *   Make small, atomic commits with clear messages (see Commit Messages section).

3.  **Create a Pull Request (PR):**
    *   Push your branch to GitHub: `git push -u origin feature/user-login-ui`.
    *   Open a Pull Request on GitHub with `develop` as the base branch.
    *   Write a clear title and description, assign at least one reviewer, and link the Trello card.

4.  **Code Review & Merge:**
    *   Address any feedback from your reviewer by pushing new commits to your branch.
    *   Once the PR is **approved**, merge it using the **"Squash and merge"** option.
    *   Delete the feature branch after a successful merge.

### Commit Messages
We will follow the **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)** specification.
*   **Format:** `type(scope): subject`
*   **Examples:**
    > **Bad:** "fixed stuff", "wip", "updated file"
    > **Good:** `feat: Add OTP verification for user signup`
    > **Good:** `fix(payment): Handle failed bKash transaction`
    > **Good:** `docs: Update API documentation for parking endpoints`

### Definition of Done (DoD)
The DoD is our shared agreement on what it means for a task to be complete. A Trello card can only be moved to the **"Done"** column when it meets all of the following criteria:

- [ ] **Code is Complete:** All required logic is implemented.
- [ ] **Standards are Met:** The code is formatted with Prettier and passes all ESLint checks.
- [ ] **Code has been Reviewed:** The Pull Request has been **approved** by at least one other team member.
- [ ] **Code is Merged:** The approved PR has been successfully merged into the `develop` branch.
- [ ] **Functionality is Tested:** The feature works as expected locally with no known critical bugs.
- [ ] **Trello is Updated:** The card has been moved to the "Done" column.
Use Arrow Up and Arrow Down to select a turn, Enter to jump to it, and Escape to return to the chat.
