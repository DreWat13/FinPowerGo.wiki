# Features and Modules

## 1. Overview

FinPowerGo is organised into application modules that support access to loan information, customer records, repayment tracking, reports and user settings.

The main navigation is organised around five primary tabs:

1. Dashboard
2. Clients
3. Loans
4. Reports
5. Settings

Authentication and supporting screens are accessed through the application's navigation flow.

## 2. Authentication Module

The authentication area documents the following screens:

- Login
- Registration
- Forgot Password

The purpose of this module is to authenticate users before they access protected application information.

Supabase Authentication is used as the documented authentication service.

## 3. Dashboard Module

The Dashboard provides an overview of relevant loan and portfolio information.

The documented dashboard concept includes:

- Active loans.
- Principal disbursed.
- Principal repaid.
- Outstanding loan balances.
- Overdue loans.
- Repayments due during the current week.
- Quick access to common actions.
- Items requiring attention.

The dashboard is intended to help sales representatives understand their portfolio position without opening individual records.

## 4. Client Management Module

The Clients module supports customer record management.

Documented functions include:

- Viewing client records.
- Searching for clients.
- Registering new clients.
- Viewing client details.
- Editing client information.
- Accessing related loan information.

The database design also includes a client archiving approach to preserve historical financial records.

## 5. Loan Management Module

The Loans module supports access to loan records and their related information.

Documented functions include:

- Viewing loans.
- Creating loan records.
- Viewing loan details.
- Editing loan information.
- Monitoring loan status.
- Accessing repayment information.
- Accessing related client information.

The project documentation also describes loan approval, payment processing and loan-status logic.

## 6. Repayment Tracking

Repayment information is stored as transaction records associated with loans.

The documented design supports:

- Recording repayment transactions.
- Tracking payments against loans.
- Viewing transaction history.
- Monitoring outstanding balances.
- Supporting loan-status updates through database logic.

Actual repayment calculations and transaction behaviour should be verified through application testing.

## 7. Reports Module

The Reports module is intended to provide access to financial and portfolio information.

The project documentation describes six report areas and export functionality.

Report information may include loan and repayment records, portfolio summaries and outstanding balances, according to the implemented report definitions.

PDF and Excel export capabilities are included in the documented project scope. Confirm the available report types and export behaviour in the running application.

## 8. Statement Generation

FinPowerGo is designed to generate digital loan statements.

The documented implementation uses Expo Print and Expo Sharing to support document generation and sharing through device capabilities.

Statements are intended to make loan information easier to access and distribute without relying entirely on printed documents.

## 9. Settings and Profile

The Settings area provides access to user-related settings and profile functionality.

The broader screen-flow documentation also includes profile and activity-log screens.

## 10. Supporting Features and Integrations

The project documentation identifies the following supporting capabilities:

- Location access through Expo Location.
- Weather information through Open-Meteo.
- Exchange-rate information through Frankfurter.
- Local client-data caching through AsyncStorage.
- Data retrieval and synchronisation using TanStack React Query.
- Document printing and sharing through Expo device APIs.

## 11. Feature Verification

A feature should only be described as fully implemented after it has been tested in the application.

Use the Testing and Quality Assurance Wiki page to record test cases, expected results, actual results and defects.