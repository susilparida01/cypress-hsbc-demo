# Cypress HSBC Demo Automation

An automated end-to-end (E2E) testing project for the HSBC India website's homepage and login functionality. This project is built using Cypress and implements the **Page Object Model (POM)** design pattern for clean, maintainable, and reusable test code.

---

## 🛠️ Step-by-Step Guide: Building the Project from Scratch

Follow these steps to recreate and set up this project from scratch:

### Step 1: Initialize the Project
Create a new directory for your project and initialize it with a `package.json` file:
```bash
# Create project folder
mkdir cypress-hsbc-demo
cd cypress-hsbc-demo

# Initialize NPM project
npm init -y
```

### Step 2: Install Cypress & XPath Support
Install Cypress and the `cypress-xpath` library (for xpath selector support) as development dependencies:
```bash
npm install cypress cypress-xpath --save-dev
```

### Step 3: Initialize Cypress Folder Structure
Launch Cypress to automatically scaffold the default configuration and folder structure:
```bash
npx cypress open
```
*Note: Once the Cypress runner window opens, you can close it. It will have created the default `cypress` directory and `cypress.config.js` config file.*

### Step 4: Configure Cypress (`cypress.config.js`)
Open `cypress.config.js` in your text editor and update it with the default environment settings (base URL, viewport resolution, command timeout, etc.):
```javascript
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  e2e: {
    baseUrl: "https://www.hsbc.co.in/",
    viewportWidth: 1280,
    viewportHeight: 720,
    chromeWebSecurity: false,
    defaultCommandTimeout: 10000,
  },
});
```

### Step 5: Configure Support File (`cypress/support/e2e.js`)
To enable XPath selectors throughout your test suite, import the `cypress-xpath` library in `cypress/support/e2e.js`:
```javascript
// Import commands.js using ES2015 syntax:
import './commands'

// Import cypress-xpath to support XPath locator strategy
import 'cypress-xpath'
```

### Step 6: Create Test Fixture Data (`cypress/fixtures/example.json`)
Create a fixture file to store test assertions and data (e.g., expected page titles and sample credentials):
```json
{
  "homepageTitle": "Open Premier Bank Account | Premium Bank Account - HSBC IN",
  "username": "testuser@gmail.com",
  "password": "test@12345"
}
```

### Step 7: Create Page Objects (POM)
Create a new folder `cypress/pages` to hold page actions and element locators.

#### 1. HSBC Home Page Object (`cypress/pages/hsbcHomePage.js`)
```javascript
class HSBCHomePage {
    // Locators
    getLogo() {
        return cy.xpath("//img[@alt='HSBC India Bank']");
    }

    getLoginButton() {
        return cy.xpath("//a[contains(text(), 'Log On')]");
    }

    // Actions
    validateLogoVisible() {
        this.getLogo().should("be.visible");
    }

    validateHomePageTitle(expectedTitle) {
        cy.title().should("eq", expectedTitle);
    }

    clickLoginButton() {
        this.getLoginButton().click({ force: true });
    }
}

export default new HSBCHomePage();
```

#### 2. HSBC Login Page Object (`cypress/pages/hsbcLoginPage.js`)
```javascript
class HSBCLoginPage {
    // Locators
    getHeader() {
        return cy.xpath("//h1[contains(text(),'Log on')]");
    }

    getContinueButton() {
        return cy.xpath("//button[contains(@id,'continue') or contains(text(),'Continue')]");
    }

    getUsernameField() {
        return cy.xpath("//input[contains(@id,'username') or @name='username']");
    }

    getRememberMeCheckbox() {
        return cy.xpath("//input[@type='checkbox']");
    }

    getTooltipIcon() {
        return cy.xpath("//button[contains(@aria-label,'username help') or contains(@aria-label,'tooltip')]");
    }

    getPopupHeader() {
        return cy.xpath("//h2[contains(text(),'username') or contains(text(),'Username')]");
    }

    getPopupCloseButton() {
        return cy.xpath("//button[contains(text(),'Close')]");
    }

    // Actions
    validateHeader() {
        this.getHeader().should("contain.text", "Log on");
    }

    validateContinueButtonExists() {
        this.getContinueButton().should("exist");
    }

    validateContinueButtonDisabled() {
        this.getContinueButton().should("be.disabled");
    }

    typeUsername(email) {
        this.getUsernameField().type(email);
    }

    validateContinueButtonEnabled() {
        this.getContinueButton().should("be.enabled");
    }

    validateRememberMeUnchecked() {
        this.getRememberMeCheckbox().should("not.be.checked");
    }

    validateTooltipPresent() {
        this.getTooltipIcon().should("be.visible");
    }

    clickTooltip() {
        this.getTooltipIcon().click({ force: true });
    }

    validatePopupHeader() {
        this.getPopupHeader().should("contain.text", "Username");
    }

    validatePopupCloseButton() {
        this.getPopupCloseButton().should("be.visible");
    }

    closePopup() {
        this.getPopupCloseButton().click({ force: true });
    }
}

export default new HSBCLoginPage();
```

### Step 8: Create the E2E Test Spec (`cypress/e2e/hsbcLoginTest.cy.js`)
Create the test spec file inside `cypress/e2e` to reference Page Objects and perform assertions:
```javascript
import homePage from "../pages/hsbcHomePage";
import loginPage from "../pages/hsbcLoginPage";

describe("HSBC Login Page Automation", () => {
    before(() => {
        cy.fixture("example").then(function (data) {
            globalThis.data = data;
        });
    });

    beforeEach(() => {
        cy.visit("/");
    });

    it("Validate HSBC Home Page and Login Flow", () => {
        // Validate HSBC Logo
        homePage.validateLogoVisible();

        // Validate Home Page Title
        homePage.validateHomePageTitle(data.homepageTitle);

        // Click on Login button
        homePage.clickLoginButton();

        // Validate Log On header
        loginPage.validateHeader();

        // Check Continue button exists
        loginPage.validateContinueButtonExists();

        // Validate Continue button is disabled
        loginPage.validateContinueButtonDisabled();

        // Type random email in username field
        loginPage.typeUsername(data.username);

        // Validate Continue button is enabled
        loginPage.validateContinueButtonEnabled();

        // Validate Remember me checkbox not checked
        loginPage.validateRememberMeUnchecked();

        // Validate tooltip is present
        loginPage.validateTooltipPresent();

        // Click on the tooltip
        loginPage.clickTooltip();

        // Validate username header in popup
        loginPage.validatePopupHeader();

        // Validate Close button
        loginPage.validatePopupCloseButton();

        // Click on Close button
        loginPage.closePopup();
    });
});
```

### Step 9: Configure Runner Scripts (`package.json`)
Add convenient script shortcuts in `package.json` to make running tests easier:
```json
"scripts": {
  "cy:open": "cypress open",
  "cy:run": "cypress run",
  "test": "npm run cy:run"
}
```

### Step 10: Run the Project
- **Headed / UI Runner Mode:**
  ```bash
  npx cypress run --headed --spec cypress/e2e/hsbcLoginTest.cy.js
  ```
- **Headless / CLI Runner Mode:**
  ```bash
  npm test
  ```

---

## 📦 Setting Up Git & Uploading to GitHub

To upload this project to a new GitHub repository, run the following commands in your terminal:

### 1. Initialize Git Repo
```bash
git init
```

### 2. Configure Git Ignore File
Create a `.gitignore` file to avoid pushing unnecessary files or dependencies:
```text
# Node modules
node_modules/

# Cypress artifacts
cypress/screenshots/
cypress/videos/
cypress/downloads/

# Log files
*.log
```

### 3. Commit Locally
```bash
git add .
git commit -m "Initial commit: Cypress POM HSBC Login spec from scratch"
git branch -M main
```

### 4. Push to GitHub
Create an empty repository on GitHub, then link and push:
```bash
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```
