### Documentation Tooling & Strategy

To ensure our code is understandable and maintainable, we use a combination of in-code documentation and this high-level wiki.

#### Our Documentation Philosophy

We differentiate our documentation to ensure the right information is in the right place:

*   **JSDoc (Documents the "What"):** Our primary tool for automated, code-level documentation is **JSDoc**. It is used for low-level, technical details that live directly alongside the code.
    *   **Use for:** Function signatures, parameter types, return values, and specific implementation notes.

*   **Project Wiki (Documents the "Why" and "How"):** This wiki is our high-level project handbook.
    *   **Use for:** Architecture decisions, setup guides, workflow rules, and feature overviews.

#### What to Document with JSDoc

As a rule, JSDoc comment blocks are required for:

*   All functions in utility and helper files (`/utils`, `/api`, etc.).
*   All backend controller and service functions.
*   All custom React hooks (`/hooks`).
*   Complex React component props that are not immediately self-explanatory.

#### JSDoc Comment Standard

All JSDoc blocks must follow this structure, clearly defining the function's purpose, parameters, and return value.

```js
/**
 * A brief, one-sentence description of what the function does.
 *
 * A more detailed description of the logic, if necessary.
 *
 * @param {type} paramName - Description of the first parameter.
 * @param {type} [optionalParam] - Description of an optional parameter (in brackets).
 * @returns {Promise<type>} Description of the value the promise resolves to.
 */
const functionName = async (paramName, optionalParam) => {
  // ... function implementation
};
#### Generating and Viewing Documentation

1.  **Generation:** To generate the static HTML documentation site, run the following command from the project's root directory:
    ```bash
    npm run docs:generate
    ```
    This will create (or update) a `/docs` folder containing the documentation website. This folder is included in `.gitignore` and should not be committed to the repository.

2.  **Access:** The latest version of the generated documentation will be hosted and available to all team members at the following link:
    **[Link to Your Hosted JSDoc Site Here]**
Use Arrow Up and Arrow Down to select a turn, Enter to jump to it, and Escape to return to the chat.
