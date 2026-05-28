# NovaWhirl - GFL0HLU

[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white)](https://www.ruby-lang.org/en/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## Table of Contents

*   [About NovaWhirl - GFL0HLU](#about-novawhirl---gfl0hlu)
    *   [The Vision Behind NovaWhirl](#the-vision-behind-novawhirl)
    *   [The GFL0HLU Identifier](#the-gfl0hlu-identifier)
*   [Key Features & Core Functionality](#key-features--core-functionality)
*   [Architecture Overview](#architecture-overview)
*   [Technology Stack Deep Dive](#technology-stack-deep-dive)
*   [Installation & Setup](#installation--setup)
    *   [Prerequisites](#prerequisites)
    *   [Getting Started](#getting-started)
    *   [Database Configuration](#database-configuration)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [Usage Guidelines](#usage-guidelines)
    *   [Administrator Access](#administrator-access)
    *   [Creating New Projects](#creating-new-projects)
*   [Security Considerations](#security-considerations)
*   [Testing Strategy](#testing-strategy)
*   [Roadmap & Future Enhancements](#roadmap--future-enhancements)
*   [Contributing to NovaWhirl](#contributing-to-novawhirl)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Enhancements](#reporting-bugs--suggesting-enhancements)
    *   [Development Workflow](#development-workflow)
*   [Credits & Acknowledgements](#credits--acknowledgements)
*   [License](#license)

---

## About NovaWhirl - GFL0HLU

Welcome to **NovaWhirl - GFL0HLU**, a cutting-edge Ruby on Rails platform engineered for secure, transparent, and highly efficient collaborative project management and knowledge exchange within specialized professional networks. NovaWhirl transcends traditional project management tools by integrating principles of data provenance, auditable transactions, and a robust framework for decentralized information flow. Our mission is to dismantle information silos, enhance data integrity, and foster unparalleled trust among collaborating entities.

### The Vision Behind NovaWhirl

In an era where data security and verifiable trust are paramount, NovaWhirl emerges as a beacon for organizations and professionals who demand more than just task tracking. We envision a future where sensitive information can be shared, processed, and archived with absolute confidence in its origin and integrity. NovaWhirl empowers teams to collaborate on complex projects, manage critical assets, and build comprehensive knowledge bases in an environment designed from the ground up for resilience and transparency.

Whether you're managing cross-organizational R&D initiatives, ensuring compliance in regulated industries, optimizing intricate supply chain logistics, or facilitating distributed governance, NovaWhirl provides the tools to streamline your operations and elevate your collaborative potential. It's not just a platform; it's an ecosystem for verifiable trust and efficiency.

### The GFL0HLU Identifier

The 'GFL0HLU' designation within NovaWhirl serves as its unique internal project identifier, signifying "Global Federated Ledger, Project Omega-Host Lambda-Unit." This code underscores NovaWhirl's foundational design philosophy: to operate as a critical node within a potentially larger, distributed, and federated ledger system. While the current iteration of NovaWhirl leverages a robust relational database for its primary data store, its architecture is meticulously crafted for future seamless integration with distributed ledger technologies (DLTs). GFL0HLU represents our commitment to building an application that is not only powerful today but also future-proof and ready for the next generation of verifiable, distributed computing paradigms.

---

## Key Features & Core Functionality

NovaWhirl is packed with features designed to facilitate secure and efficient collaboration:

*   **Secure User Authentication & Authorization:**
    *   Robust user registration, login, and password management powered by Devise.
    *   Granular role-based access control (RBAC) using Pundit, allowing for fine-grained permissions at the project, asset, and module level.
    *   Multi-factor authentication (MFA) support for enhanced security (optional configuration).
*   **Project & Task Management:**
    *   Comprehensive project creation, tracking, and lifecycle management.
    *   Intuitive task assignment, progress tracking, and deadline management.
    *   Customizable project workflows and Kanban-style boards for visual task organization.
    *   Rich text descriptions and discussions for collaborative task resolution.
*   **Secure Document & Asset Management:**
    *   Centralized repository for documents, files, and digital assets.
    *   Version control for all uploaded assets, with complete audit trails of changes and access.
    *   Secure file storage and sharing, leveraging Active Storage with configurable cloud backend support (e.g., S3, Google Cloud Storage).
    *   Automated metadata extraction and indexing for improved searchability.
*   **Decentralized Data Nodes & Provenance (Architectural Foundation):**
    *   While operating on a centralized database for current performance and management, NovaWhirl's data model is designed for eventual integration with distributed ledger concepts.
    *   Every significant action (e.g., file upload, task status change, comment submission) generates an auditable event log, laying the groundwork for verifiable data provenance.
    *   Unique identifiers for all critical data points facilitate future distributed ledger linkages.
*   **Real-time Notifications & Collaboration Tools:**
    *   Instantaneous updates and notifications via ActionCable websockets for project activities, task assignments, and document changes.
    *   Integrated discussion threads and commenting systems on tasks and documents.
    *   User presence indicators and real-time activity feeds.
*   **Advanced Search & Discovery:**
    *   Powerful search capabilities across all content, including documents, tasks, and discussions, powered by PgSearch.
    *   Intelligent filtering and sorting options to quickly locate relevant information.
*   **API-First Design:**
    *   A comprehensive RESTful API enables seamless integration with external systems and services.
    *   Secure API authentication for third-party applications.
    *   Well-documented endpoints for programmatic interaction with NovaWhirl's core functionalities.
*   **Comprehensive Audit Logs:**
    *   Detailed logging of all user activities, data modifications, and system events.
    *   Auditable trails for compliance and forensic analysis.
    *   Filterable and exportable logs for reporting.
*   **Customizable Dashboards & Reporting:**
    *   Personalized user dashboards providing an overview of assignments, project statuses, and key metrics.
    *   Dynamic reporting tools for project managers to monitor progress, resource allocation, and team performance.
*   **Multi-Tenancy Capabilities (Planned):**
    *   Designed with the potential to support multiple distinct organizations within a single application instance, each with isolated data and configurations (future development).

---

## Architecture Overview

NovaWhirl is built upon a modern Ruby on Rails architecture, adhering to best practices for scalability, maintainability, and security.

*   **MVC Pattern:** At its core, NovaWhirl leverages Rails' Model-View-Controller pattern, providing a clear separation of concerns.
    *   **Models:** Define the application's data structure and business logic (e.g., `User`, `Project`, `Task`, `Document`).
    *   **Views:** Handle the presentation layer, rendered using ERB templates and styled with Tailwind CSS.
    *   **Controllers:** Act as intermediaries, processing user input, interacting with models, and preparing data for views.
*   **RESTful API:** A dedicated API layer handles requests from frontend JavaScript and external integrations, ensuring a clean interface and enabling a decoupled architecture.
*   **Frontend Interactivity (Hotwire & Stimulus.js):** NovaWhirl utilizes the Hotwire approach, combining server-rendered HTML with minimal JavaScript for dynamic interfaces. Stimulus.js provides a lightweight, convention-over-configuration framework for attaching JavaScript behavior directly to HTML.
*   **Background Processing (Sidekiq):** CPU-intensive or long-running tasks (e.g., document processing, large data imports/exports, sending notifications) are offloaded to background jobs managed by Sidekiq and Redis, ensuring a responsive user experience.
*   **Websockets (ActionCable):** Real-time features like live notifications, activity feeds, and collaborative updates are powered by Rails' ActionCable, providing efficient bidirectional communication between clients and the server.
*   **Database:** PostgreSQL serves as the primary relational database, chosen for its robustness, reliability, and advanced features like JSONB and full-text search capabilities.
*   **Caching:** Redis is employed for various caching mechanisms, speeding up data retrieval and reducing database load.
*   **Cloud Storage Integration:** Active Storage handles file uploads and attachments, configured to integrate seamlessly with cloud storage providers like Amazon S3 or Google Cloud Storage in production environments.

---

## Technology Stack Deep Dive

NovaWhirl stands on the shoulders of robust, open-source technologies:

*   **Backend:**
    *   **Ruby 3.x:** The powerful and elegant programming language.
    *   **Ruby on Rails 7.x:** The full-stack web application framework.
    *   **PostgreSQL 14+:** The primary relational database, known for its reliability and advanced features.
    *   **Redis:** In-memory data store for caching, session management, and Sidekiq job queue.
    *   **Sidekiq:** High-performance background job processing with Redis.
    *   **Devise:** Flexible authentication solution for Rails.
    *   **Pundit:** Minimalist authorization (policy-based access control).
    *   **Active Storage:** Integrated file uploads and attachment management.
    *   **ActionCable:** Real-time web functionality using WebSockets.
    *   **PgSearch:** Powerful full-text search integration with PostgreSQL.
    *   **Dotenv-Rails:** Loads environment variables from `.env` into `ENV`.
    *   **Bullet:** N+1 query detection.
    *   **Rack-Attack:** Protects against various malicious attacks.
    *   **Kaminari:** Pagination library.
*   **Frontend:**
    *   **Stimulus.js:** A modest JavaScript framework for HTML-centric frontend development (part of Hotwire).
    *   **Tailwind CSS:** A utility-first CSS framework for rapid UI development.
    *   **PostCSS & Autoprefixer:** For processing CSS and adding vendor prefixes.
    *   **ESBuild:** A fast JavaScript bundler.
*   **Testing:**
    *   **RSpec:** Behavior-Driven Development (BDD) framework for Ruby.
    *   **Capybara:** Integration testing for web applications.
    *   **FactoryBot:** A library for creating test data.
    *   **Faker:** Generates fake data for testing and development.
    *   **WebMock:** Stubbing HTTP requests in tests.
    *   **SimpleCov:** Code coverage analysis.
*   **Development Tools:**
    *   **RuboCop:** A Ruby static code analyzer and code formatter.
    *   **Foreman/Overmind:** Manages multiple processes (Rails server, Sidekiq, ESBuild) in development.

---

## Installation & Setup

Follow these steps to get NovaWhirl up and running on your local machine for development and testing.

### Prerequisites

Ensure you have the following installed on your system:

*   **Ruby:** Version 3.1.x or higher. We recommend using `rbenv` or `RVM` for managing Ruby versions.
    ```bash
    ruby -v # Should show 3.x.x
    ```
*   **Rails:** Version 7.x or higher.
    ```bash
    rails -v # Should show 7.x.x
    ```
*   **PostgreSQL:** Version 14 or higher.
    ```bash
    psql --version # Should show 14.x
    ```
*   **Node.js:** Version 18.x or higher.
    ```bash
    node -v # Should show v18.x.x
    ```
*   **Yarn:** Version 1.x or higher (or npm).
    ```bash
    yarn -v # Should show 1.x.x
    ```
*   **Git:** For cloning the repository.
    ```bash
    git --version
    ```
*   **Redis:** For Sidekiq and caching.
    ```bash
    redis-server --version # Or check your service status
    ```

### Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YourOrganization/nova-whirl-gfl0hlu.git
    cd nova-whirl-gfl0hlu
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    # or if you prefer npm:
    # npm install
    ```

4.  **Environment Variables:**
    NovaWhirl uses environment variables for sensitive data and configuration. Create a `.env` file in the root directory of the project based on `.env.example`:

    ```bash
    cp .env.example .env
    ```

    Open `.env` and fill in the necessary details. At a minimum, you'll need to set `SECRET_KEY_BASE`. You can generate a new one with `rails secret`.

    ```ini
    # .env
    SECRET_KEY_BASE=<Your_Generated_Secret_Key>
    RAILS_ENV=development
    DATABASE_URL=postgresql://localhost/novawhirl_development
    REDIS_URL=redis://localhost:6379/0
    # Add any other API keys or external service credentials here
    ```

### Database Configuration

NovaWhirl uses PostgreSQL.

1.  **Create Databases:**
    ```bash
    rails db:create
    ```
    This will create `novawhirl_development` and `novawhirl_test` databases.

2.  **Run Migrations:**
    ```bash
    rails db:migrate
    ```

3.  **Seed Initial Data (Optional but Recommended):**
    To populate your development database with some initial users, projects, and tasks for easier testing:
    ```bash
    rails db:seed
    ```
    *Note: The seed file typically creates an administrator user. Check `db/seeds.rb` for default credentials.*

### Running the Application

Ensure Redis is running in the background. Then, you can start the Rails server, Sidekiq, and the JavaScript build process using `bin/dev`:

```bash
bin/dev
```
This command, powered by `foreman` or `heroku-local`, will start:
*   The Rails development server (`rails s`)
*   The JavaScript build watcher (`yarn build --watch` or `npm run build --watch`)
*   The Sidekiq worker (`bundle exec sidekiq`)

Alternatively, you can start them separately:

1.  **Start the Rails Server:**
    ```bash
    rails s
    ```
    The application will be accessible at `http://localhost:3000`.

2.  **Start the JavaScript Build Watcher:**
    In a separate terminal:
    ```bash
    yarn build --watch
    # or npm run build --watch
    ```

3.  **Start Sidekiq (for background jobs):**
    In another separate terminal:
    ```bash
    bundle exec sidekiq
    ```

### Running Tests

To ensure everything is working correctly, run the test suite:

```bash
bundle exec rspec
```

This will execute all RSpec tests. For specific tests, refer to the RSpec documentation.

---

## Usage Guidelines

Once NovaWhirl is up and running, here are some basic usage instructions.

### Administrator Access

After seeding your database (`rails db:seed`), an initial administrator account is usually created. Check `db/seeds.rb` for the default email and password.
Typically, this might be:
*   **Email:** `admin@example.com`
*   **Password:** `password` (or similar)

Log in with these credentials to access the full administrative features, including user management, system configurations, and an overview of all projects. **Remember to change the default password immediately after logging in.**

### Creating New Projects

1.  Navigate to the "Projects" section from the dashboard.
2.  Click on the "New Project" button.
3.  Fill in the project details: name, description, start/end dates, and assign initial members.
4.  Once created, you can define tasks, upload documents, and invite more collaborators.

---

## Security Considerations

Security is a paramount concern for NovaWhirl, especially given its role in handling sensitive information. We adhere to common Rails security best practices and implement several measures:

*   **Authentication & Authorization:** Strong user authentication via Devise and granular, policy-based authorization with Pundit ensures only authorized users can access specific resources and perform actions.
*   **Password Security:** Passwords are never stored in plain text. Devise handles password hashing using bcrypt.
*   **CSRF Protection:** Rails' built-in Cross-Site Request Forgery (CSRF) protection is enabled by default to prevent unauthorized command execution.
*   **XSS Protection:** HTML escaping is used extensively in views to prevent Cross-Site Scripting (XSS) attacks.
*   **SQL Injection Prevention:** ActiveRecord's ORM actively sanitizes inputs, preventing SQL injection vulnerabilities.
*   **Dependency Auditing:** Tools like `bundler-audit` or `brakeman` are regularly used to scan for known vulnerabilities in third-party gems.
*   **Environment Variables for Secrets:** Sensitive configurations (API keys, secrets) are managed via environment variables (`.env` in development, platform-specific methods in production) and are never committed to the repository.
*   **Rate Limiting:** `rack-attack` is configured to protect against brute-force attacks and excessive requests.
*   **Secure Headers:** Appropriate security headers (e.g., Content Security Policy, X-Frame-Options) are configured to mitigate various web vulnerabilities.
*   **Regular Updates:** Keeping Ruby, Rails, and all gem dependencies updated is crucial for patching known security flaws.

While NovaWhirl is designed with security in mind, ongoing vigilance and adherence to best practices are essential.

---

## Testing Strategy

NovaWhirl employs a comprehensive testing strategy to ensure reliability, prevent regressions, and facilitate feature development:

*   **Unit Tests (RSpec):**
    *   Focus on individual models, methods, and small, isolated components.
    *   Verify the core business logic and data transformations.
    *   Located in `spec/models`, `spec/lib`, etc.
*   **Request/Integration Tests (RSpec, Request Specs):**
    *   Test the interaction between controllers, routes, and models.
    *   Verify API endpoints and HTTP responses.
    *   Located in `spec/requests`.
*   **System/Feature Tests (RSpec, Capybara):**
    *   Simulate user interaction with the application through a browser.
    *   Test end-to-end user flows and ensure the UI behaves as expected.
    *   Located in `spec/system`.
*   **Background Job Tests (RSpec, Sidekiq::Testing):**
    *   Verify that background jobs are enqueued correctly and execute their logic as expected.
    *   Located in `spec/jobs`.
*   **Code Coverage:**
    *   `SimpleCov` is integrated to measure test coverage, aiming for a high percentage to ensure critical parts of the codebase are well-tested.

**Running Tests:**
To execute the full test suite:
```bash
bundle exec rspec
```

To run a specific test file:
```bash
bundle exec rspec spec/models/project_spec.rb
```

To run tests with code coverage report generation:
```bash
RAILS_ENV=test COVERAGE=true bundle exec rspec
```

---

## Roadmap & Future Enhancements

NovaWhirl is continuously evolving. Here's a glimpse into our current roadmap and future aspirations:

**Version 1.0 (Current Release - GFL0HLU Base):**
*   Core Project & Task Management
*   Secure Document Management with Versioning
*   User Authentication & Authorization (Devise, Pundit)
*   Real-time Notifications (ActionCable)
*   Advanced Search (PgSearch)
*   Robust API for external integrations
*   Comprehensive Audit Logs

**Version 1.1 (Short-Term - Feature Enhancements & Optimizations):**
*   **Enhanced UI/UX:** Further refinement of user interfaces, accessibility improvements.
*   **Customizable Workflows:** Allow project managers to define custom task statuses and transitions.
*   **Advanced Reporting:** More detailed and customizable project reports and analytics dashboards.
*   **Two-Factor Authentication (2FA):** Integrate options for SMS or authenticator app 2FA.
*   **File Previews:** Support for in-browser previews of common document types (PDF, Office documents).
*   **Activity Feeds:** Consolidated, filterable activity streams for users and projects.
*   **Performance Optimizations:** Continuous efforts to improve database query performance and frontend rendering.

**Version 2.0 (Mid-to-Long-Term - Strategic Expansion & GFL Integration):**
*   **Full GFL Integration:** Seamless, verifiable integration with distributed ledger technologies for select data points (e.g., critical asset provenance, immutable audit trails). This is where 'GFL0HLU' truly comes to life.
*   **Multi-Tenancy:** Support for multiple organizations with isolated data within a single NovaWhirl instance.
*   **External Integrations Marketplace:** Develop a framework for easily integrating with popular third-party tools (e.g., Slack, Jira, GitHub).
*   **AI-Powered Assistance:** Explore AI/ML capabilities for smart task suggestions, document tagging, and anomaly detection.
*   **Offline Mode:** Limited functionality for accessing and working with project data offline, with subsequent synchronization.
*   **Advanced Data Visualization:** More interactive charts and graphs for project progress, resource allocation, and trends.

---

## Contributing to NovaWhirl

We welcome contributions from the community to make NovaWhirl even better! Whether you're fixing a bug, adding a new feature, improving documentation, or optimizing performance, your help is invaluable.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We strive to foster an open and welcoming environment.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `nova-whirl-gfl0hlu` repository to your GitHub account.
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YourGitHubUsername/nova-whirl-gfl0hlu.git
    cd nova-whirl-gfl0hlu
    ```
3.  **Create a Feature Branch:** Always work on a new branch for your changes. This keeps your main branch clean and makes pull requests easier to manage.
    ```bash
    git checkout -b feature/your-awesome-feature-name
    ```
    For bug fixes:
    ```bash
    git checkout -b bugfix/fix-issue-123
    ```
4.  **Make Your Changes:** Implement your bug fix or feature. Remember to:
    *   **Write Tests:** Ensure your changes are covered by appropriate RSpec tests (unit, integration, system).
    *   **Follow Code Style:** Adhere to the existing code style. We use `RuboCop` for Ruby and maintain consistent frontend practices. Run `bundle exec rubocop -A` to auto-correct some style issues.
    *   **Keep Commits Atomic:** Make small, focused commits with clear, descriptive messages.
5.  **Run Tests:** Before pushing, always ensure all tests pass:
    ```bash
    bundle exec rspec
    ```
6.  **Push Your Branch:**
    ```bash
    git push origin feature/your-awesome-feature-name
    ```
7.  **Open a Pull Request:** Go to your forked repository on GitHub and open a Pull Request against the `main` branch of the original `nova-whirl-gfl0hlu` repository.
    *   Provide a clear title and detailed description of your changes.
    *   Reference any related issues (e.g., "Closes #123" or "Fixes #456").
    *   Explain the "why" behind your changes and any design decisions made.

### Reporting Bugs & Suggesting Enhancements

*   **Reporting Bugs:** If you find a bug, please open an issue on our [GitHub Issues](https://github.com/YourOrganization/nova-whirl-gfl0hlu/issues) page.
    *   Provide a clear and concise description of the bug.
    *   Include steps to reproduce the issue.
    *   Mention your environment (OS, Ruby version, Rails version, browser).
    *   Include any error messages or stack traces.
    *   Attach screenshots or screen recordings if helpful.
*   **Suggesting Enhancements:** We love new ideas! Feel free to open an issue to suggest new features or improvements.
    *   Clearly describe the proposed feature.
    *   Explain why it would be beneficial to NovaWhirl.
    *   Provide any mockups or examples if applicable.

### Development Workflow

We largely follow a `git-flow` like methodology, primarily utilizing feature branches that diverge from `main` and are merged back via pull requests.

1.  **`main` Branch:** Represents the latest stable and deployable version of the application.
2.  **`develop` Branch (optional, but encouraged for larger projects):** Used as an integration branch for ongoing development. Pull requests might target `develop` before being merged into `main` for release.
3.  **Feature Branches:** All new features or bug fixes are developed in dedicated branches off `main` (or `develop`).
4.  **Pull Requests:** Mandatory for merging any code into `main` (or `develop`). Requires review by at least one other maintainer.

---

## Credits & Acknowledgements

NovaWhirl is a collaborative effort, and we extend our gratitude to:

*   **The Ruby on Rails Core Team and Community:** For creating and maintaining such an incredible framework and ecosystem.
*   **PostgreSQL, Redis, Sidekiq, and all Open Source Project Maintainers:** For their foundational work that makes projects like NovaWhirl possible.
*   **Design & Development Leads:**
    *   Dr. Alistair Finch (Lead Architect, GFL0HLU Integration)
    *   Ms. Serena Vance (Lead Backend Engineer)
    *   Mr. Kai Chen (Lead Frontend Developer)
    *   Dr. Evelyn Reed (Product Vision & Strategy)
*   **Our Early Alpha & Beta Testers:** Your invaluable feedback has shaped NovaWhirl significantly.

This project is built upon a vast array of open-source libraries and tools, without which its creation would not have been possible. We are deeply grateful to the open-source community.

---

## License

NovaWhirl - GFL0HLU is released under the [MIT License](LICENSE.md).

---