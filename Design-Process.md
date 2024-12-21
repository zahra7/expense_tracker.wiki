# Core Features
### 1. Expense Tracking: 
* Record daily expenses with date, amount, category, and description.
* View expenses by day, month, or custom date range.
### 2. Categorization
* Create, update, and delete categories.
* Assign categories to expenses.
### 3. Budget Management
* Set monthly budgets for categories.
* Notify if expenses exceed the budget.
### 4. Reports
* Generate monthly and category-wise expense summaries.
* Compare expenses against the set budget.

# Optional Features
* Multi-user support.
* Recurring expenses.
* Export reports to CSV or PDF.
* Visual charts (e.g., pie chart for expenses by category).

# Stakeholders
* Primary Users: Individuals or families tracking personal expenses.

# Functional and Non-Functional Requirements
### Functional Requirements
* Add, view, edit, and delete expenses.
* Manage categories.
* Set and track budgets.
* Generate reports for insights.

### Non-Functional Requirements
* Usability: Simple and intuitive interface.
* Scalability: Ability to handle increasing numbers of expenses/categories.
* Performance: Fast retrieval and storage of data.
* Portability: Should work on various platforms (Windows, macOS, Linux).
* Security: Protect sensitive data (e.g., passwords, if multi-user support is added).

# Technology Stack
### Backend
* Language: Java
* Database: PostgreSQL for relational storage.
### Frontend
* Console Application (for simplicity) or
* JavaFX (for GUI).
### Build Tools
* Maven.
### Testing
* JUnit for unit tests.
* Mockito for mocking dependencies.

# High-Level Architecture
### 1. Layered Architecture
* Presentation Layer: Handles user interaction (e.g., Console or JavaFX GUI).
* Service Layer: Contains business logic (e.g., adding expenses, generating reports).
* Data Access Layer (DAL): Interacts with the database (e.g., CRUD operations).
* Database: Stores persistent data (expenses, categories, budgets).
### 2. Component Diagram
![Component Diagram](https://github.com/zahra7/expense_tracker/blob/main/imgs/component-diagram.png)

# Data Design
### 1. Expense
* ID (Primary Key)
* Date
* Amount
* Category (Foreign Key)
* Description
### 2. Category
* ID (Primary Key)
* Name
### 3. Budget
* ID (Primary Key)
* Month-Year
* Category (Foreign Key)
* Amount

![Data Design](https://github.com/zahra7/expense_tracker/blob/main/imgs/data-diagram.png)

# Use Case Scenarios
![Uses cases](https://github.com/zahra7/expense_tracker/blob/main/imgs/uses-diagram.png)

# Class Diagram
![Class Diagram](https://github.com/zahra7/expense_tracker/blob/main/imgs/class-diagram.png)