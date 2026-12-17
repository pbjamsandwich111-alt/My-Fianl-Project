# Zero-Based Budget App

A beginner-level Java budgeting application using Spring Boot, JSP, Maven, and an H2 database.

## What it does
- Creates separate users with their own monthly income, categories, and expenses.
- Saves information in a local H2 database file.
- Lets users assign income to budget categories.
- Records expenses and calculates category balances.
- Shows how much income has not yet been assigned.

## Requirements
- Java 17
- Maven
- IntelliJ IDEA or another Java IDE

## Run the project
1. Unzip the project.
2. Open the `ZeroBasedBudgetApp` folder in IntelliJ as a Maven project.
3. Make sure the project uses JDK 17.
4. Wait for Maven to download the dependencies.
5. Run `BudgetApplication.java`.
6. Open http://localhost:8080 in your browser.

## How to use
1. Enter a username and monthly income.
2. Add budget categories. Use category names that match the expense type choices, such as `HOUSING`, `GROCERIES`, `TRANSPORTATION`, `SAVINGS`, `DEBT`, `ENTERTAINMENT`, or `OTHER`.
3. Assign an amount to each category.
4. Add expenses and choose the matching expense type.
5. Review the summary, category balances, and expense list.

## How the classes meet the project rubric
- `User`: holds a username and monthly income.
- `Budget`: holds totals used in the budget summary.
- `Category`: holds the planned and spent amount for a category.
- `Expense`: represents an expense.
- `BudgetManager`: performs database actions and budget calculations.
- `Transaction`: abstract parent class for transactions. `Expense` extends it.
- `ExpenseType`: enum listing the available expense types.

## Notes
- Usernames must be unique.
- The H2 database is stored in the project's `data` folder, so data remains after restarting the application.
- This is a class project, not a secure financial service. It does not connect to bank accounts or store passwords.
- This starter version does not include editing or deleting individual expenses.
