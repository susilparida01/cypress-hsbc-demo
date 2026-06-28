# Cypress HSBC Demo Automation

An automated end-to-end (E2E) testing project for the HSBC India website's homepage and login functionality. This project is built using Cypress and implements the Page Object Model (POM) design pattern for clean, maintainable, and reusable test code.

## 🚀 Tech Stack

- **Framework:** [Cypress](https://www.cypress.io/)
- **Language:** JavaScript
- **Design Pattern:** Page Object Model (POM)
- **Locators:** CSS Selectors & XPath (`cypress-xpath`)

---

## 📁 Folder Structure

```text
cypress-hsbc-demo/
├── cypress/
│   ├── e2e/
│   │   └── hsbcLoginTest.cy.js    # Test spec file containing the test scenarios
│   ├── fixtures/
│   │   └── example.json           # Test data (e.g., page titles, credentials)
│   ├── pages/
│   │   ├── hsbcHomePage.js        # Page Object class for HSBC Home Page
│   │   └── hsbcLoginPage.js       # Page Object class for HSBC Login Page
│   └── support/
│       ├── commands.js            # Custom Cypress commands (if any)
│       └── e2e.js                 # Global configuration/import for Cypress support
├── cypress.config.js              # Cypress settings (baseUrl, viewport size, etc.)
├── package.json                   # Project dependencies and script runner configurations
├── .gitignore                     # Git ignore rules for node_modules and Cypress artifacts
└── README.md                      # Project documentation (this file)
```

---

## 🛠️ Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) (v16 or higher recommended) installed on your system.

### Installation

1. Clone this repository (once pushed to GitHub):
   ```bash
   git clone <your-repository-url>
   cd cypress-hsbc-demo
   ```

2. Install the project dependencies:
   ```bash
   npm install
   ```

---

## 🏃 Running Tests

You can run the Cypress tests in two modes:

### 1. Headless Mode (CLI)

To run tests in headless mode (perfect for CI/CD pipelines):
```bash
npm test
```
or
```bash
npm run cy:run
```

### 2. Interactive Mode (Cypress Runner UI)

To open the Cypress Test Runner and run tests interactively:
```bash
npm run cy:open
```
After running this command:
1. Select **E2E Testing**.
2. Select your preferred browser (e.g., Chrome, Electron).
3. Click on **Start E2E Testing in [Browser]**.
4. Click on the `hsbcLoginTest.cy.js` spec file to execute the tests.

---

## ⚙️ Configuration Details

Key Cypress configuration details specified in `cypress.config.js`:
- **Base URL:** `https://www.hsbc.co.in/`
- **Viewport:** `1280` x `720` (Desktop resolution)
- **Command Timeout:** `10,000 ms`
- **Chrome Web Security:** Disabled (`false`) to prevent cross-origin issues during test navigation
