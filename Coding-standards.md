# Team Coding & Collaboration Standards

This document outlines the universal principles, automated tooling, and collaborative workflows our team will follow. Adhering to these standards is crucial for maintaining a high-quality, readable, and scalable codebase.

---

## 1. Universal Principles

These are the core philosophies that guide our code.

### Naming Conventions
*   **Be Descriptive:** Names must reveal intent.
    > **Good:** `calculateParkingDuration()`, `userHasActiveBooking`
    > **Bad:** `calcTime()`, `flag`
*   **Be Consistent:** We will adhere to the following casing conventions across the entire project.
    *   **`PascalCase`** for Classes and React Components (e.g., `ParkingLot`, `UserCard`).
    *   **`camelCase`** for variables and functions (e.g., `findAvailableSpot`).
    *   **`SCREAMING_SNAKE_CASE`** for constants (e.g., `MAX_PARKING_CAPACITY`).
*   **Language:** Use **English** for all variable names, function names, and comments.

### Comments and Documentation
*   **Explain "Why," Not "What":** Good code is self-documenting. Comments should explain *why* a complex or non-obvious decision was made.
    > **Bad:** `// increment count by 1`
    > `count++;`
    > **Good:** `// We add a 5-minute buffer to allow users to exit the garage.`
    > `exitTime.addMinutes(5);`
*   **Function/Method Headers:** Every major function or API endpoint should have a comment block explaining what it does, its parameters, and what it returns.

### Core Software Design Principles
*   **DRY (Don't Repeat Yourself):** If you see the same block of code twice, abstract it into a reusable function or a shared component. Duplication is a primary source of maintenance nightmares.
*   **KISS (Keep It Simple, Stupid):** Favor simple, readable code over clever, complex one-liners. Write code for the next developer (which might be you in three months).

### File Organization
*   We will **group files by feature**. This keeps related code (controllers, models, components) together, making it easier to work on a specific part of the application.
    > **Example Structure:**
    > `/user`
    >   `user.controller.js`
    >   `user.model.js`
    >   `user.routes.js`
    > `/parking`
    >   `parking.controller.js`
    >   `ParkingCard.jsx`

---

## 2. Automation: Enforcing the Standards

We will not rely on human memory to enforce style. We will use the following tools to do the heavy lifting automatically.

### Linters (Find Errors & Bad Practices)
A linter analyzes code to find potential bugs, unused variables, and violations of best practices.
*   **JavaScript/TypeScript:** Use **ESLint**. We will adopt a pre-made config like the **Airbnb Style Guide** to avoid debating individual rules.
*   **Python:** Use **Flake8** or **Pylint**. We will adhere to **PEP 8**.
*   **PHP:** Use **PHP_CodeSniffer**. We will adhere to **PSR-12**.

### Formatters (Fix the Style Automatically)
Formatters automatically rewrite code to match a consistent style. This ends all debates about tabs vs. spaces.
*   **JavaScript/HTML/CSS/JSON:** Use **Prettier**. All team members must configure their editor to **"Format on Save"**.
*   **Python:** Use **Black**. It is an opinionated formatter that leaves no room for argument.

### EditorConfig
A `.editorconfig` file will be added to the root of the project. This file tells everyone's code editor (VS Code, WebStorm, Atom, etc.) how to handle basic formatting (character set, indent style, etc.), ensuring consistency across different operating systems and editors.

---

## 3. Workflow and Collaboration Standards

How we work together is just as important as the code we write.

### Git Branching Strategy: Feature Branching (GitHub Flow)
*   The `main` branch always contains production-ready, stable code.
*   **Never commit directly to `main`**.
*   Create a **new branch** for every new task, bug fix, or feature.
    *   *Examples:* `feature/user-login`, `fix/parking-fee-calculation`

### Pull Requests (PRs) & Code Reviews
*   **Mandatory Reviews:** No code gets merged into `main` without being reviewed and approved by **at least one** other teammate.
*   **Purpose:** PRs are not just for finding bugs. They are for sharing knowledge, ensuring standards are followed, and improving the overall design.
*   **Be Constructive:** Reviews must be polite and constructive. Critique the code, not the coder.

### Commit Messages
Write clear, meaningful commit messages. We will follow the **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)** specification.
*   **Format:** `type(scope): subject`
*   **Examples:**
    > **Bad:** "fixed stuff", "wip", "updated file"
    > **Good:** `feat: Add OTP verification for user signup`
    > **Good:** `fix(payment): Handle failed bKash transaction`
    > **Good:** `docs: Update API documentation for parking endpoints`