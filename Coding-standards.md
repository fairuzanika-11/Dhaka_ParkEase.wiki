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
│
├── App.js                # Main app starter
├── index.js              # Entry point
├── .env                  # For environment variables
├── src/
│   ├── assets/           # Images, fonts, icons
│   ├── components/       # Reusable UI components (Button, Card, etc.)
│   ├── screens/          # Major screens (LoginScreen, DashboardScreen, etc.)
│   ├── navigations/      # React Navigation config
│   ├── styles/           # Common styles and theming
│   ├── utils/            # Utility functions, constants
│   └── api/              # API calls if needed
│
└── package.json
│
├── App.js                # Main app starter
├── index.js              # Entry point
├── .env                  # For environment variables
├── src/
│   ├── assets/           # Images, fonts, icons
│   ├── components/       # Reusable UI components (Button, Card, etc.)
│   ├── screens/          # Major screens (LoginScreen, DashboardScreen, etc.)
│   ├── navigations/      # React Navigation config
│   ├── styles/           # Common styles and theming
│   ├── utils/            # Utility functions, constants
│   └── api/              # API calls if needed
│
└── package.json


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

## 3. Enforcing the Standards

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
5.  **Stylesheet Usage**

•⁠  ⁠Always use StyleSheet.create()

⁠ js
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
});
 ⁠

•⁠  ⁠Never use plain objects

⁠ js
const styles = {
  container: {
    flex: 1,
  },
};
 ⁠

### Inline Styles

•⁠  ⁠Use inline styles only for dynamic values

⁠ js
<View style={[styles.box, { width: dynamicWidth }]} />
 ⁠

•⁠  ⁠Dont Use inline styles for static values

⁠ js
<View style={{ padding: 16, backgroundColor: '#fff' }} />
 ⁠

## JavaScript Best Practices

### Arrow Functions

•⁠  ⁠Use arrow functions for callbacks

⁠ js
const handlePress = () => {
  console.log('Pressed');
};
 ⁠

•⁠  ⁠Implicit return for simple functions

⁠ js
const getFullName = (first, last) => `${first} ${last}`;
 ⁠

### Array Methods

•⁠  ⁠Use map, filter, reduce instead of loops

⁠ js
const userNames = users.map(user => user.name);
const activeUsers = users.filter(user => user.isActive);
 ⁠

•⁠  ⁠Never use traditional for loops when array methods work

⁠ js
for (let i = 0; i < users.length; i++) {
  names.push(users[i].name);
}
 ⁠

## React Native Best Practices

•⁠  ⁠Use FlatList for long lists

⁠ js
<FlatList
  data={items}
  renderItem={({ item }) => <ItemCard item={item} />}
  keyExtractor={item => item.id}
/>
 ⁠

•⁠  ⁠Dont use ScrollView with map for long lists

⁠ js
<ScrollView>
  {items.map(item => <ItemCard key={item.id} item={item} />)}
</ScrollView>
 ⁠

### Platform-Specific Code

•⁠  ⁠Use Platform module for platform-specific code

⁠ js
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === 'ios' ? 20 : 0,
  },
});
 ⁠

•⁠  ⁠Use ⁠ Platform.select ⁠ for multiple values

⁠ js
const padding = Platform.select({
  ios: 20,
  android: 10,
  default: 0,
});
 ⁠

## Git Commit Standards

•⁠  ⁠Write clear, descriptive commit messages
•⁠  ⁠Start with a verb: ⁠ Add ⁠, ⁠ Fix ⁠, ⁠ Update ⁠, ⁠ Remove ⁠, ⁠ Refactor ⁠

Examples:

⁠ Add user authentication flow ⁠

⁠ Fix navigation bug on Android ⁠

⁠ Update profile screen UI ⁠

⁠ Remove deprecated API calls ⁠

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
