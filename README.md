# 🎭 Playwright TypeScript E2E Framework

A scalable, maintainable **End-to-End Test Automation Framework** built with **Playwright** and **TypeScript**, following best practices for modern QA engineering.

## 🚀 Tech Stack

- **Playwright** (TypeScript) — Cross-browser E2E automation
- - **Cucumber** — BDD test scenarios aligned to business requirements
  - - **Page Object Model** — Maintainable and reusable test architecture
    - - **GitHub Actions** — CI/CD pipeline integration
      - - **Allure Reports** — Comprehensive test reporting
       
        - ## 📁 Project Structure
       
        - ```
          playwright-ts-e2e-framework/
          ├── src/
          │   ├── pages/          # Page Object classes
          │   ├── tests/          # Test spec files
          │   ├── features/       # Cucumber feature files
          │   ├── step-definitions/ # BDD step definitions
          │   └── utils/          # Helpers and utilities
          ├── .github/
          │   └── workflows/      # CI/CD pipeline configs
          ├── playwright.config.ts
          └── package.json
          ```

          ## ✅ Features

          - End-to-end and regression test coverage for web applications
          - - BDD scenarios written in Gherkin for business readability
            - - Cross-browser testing: Chromium, Firefox, WebKit
              - - Parallel test execution for faster feedback
                - - Integrated with CI/CD pipelines (GitHub Actions)
                  - - Detailed HTML and Allure reporting
                    - - Functional, smoke, sanity, and exploratory test suites
                     
                      - ## 🛠️ Setup & Run
                     
                      - ```bash
                        # Install dependencies
                        npm install

                        # Run all tests
                        npx playwright test

                        # Run with UI mode
                        npx playwright test --ui

                        # Generate report
                        npx allure generate allure-results --clean -o allure-report
                        ```

                        ## 👨‍💻 Author

                        **Ranga Harish S** — QA Automation Engineer | 6+ yrs
                        [LinkedIn](https://www.linkedin.com/in/ranga-harish-s-0b9a674b)
