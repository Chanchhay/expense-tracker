# Project: Expense Tracker Web App

## Tech stack
- Frontend: Next.js
- Backend: Spring Boot
- Database: PostgreSQL

## Main goal
**Users can create an account, log in, and manage their own income and expense records.**

## features
### 1. Authentication
Users can:
- register an account
- log in
- log out
#### Register fields
- name
- email
- password
- confirm password
#### Login fields
- email
- password
### 2. Dashboard
After login, users land on the dashboard.
The dashboard shows:
- total income
- total expense
- current balance
- recent transactions
### 3. Transaction management
Users can:
- add a transaction
- view their transactions
- edit a transaction
- delete a transaction
Each transaction contains:
- amount
- type (income or expense)
- category
- date
- note
### 4. Category management
Users can:
- view categories
- create their own category
Example categories:
- Food
- Transport
- Salary
- Shopping
- Bills
- Other
### 5. Filtering
Users can filter transactions by:
- type
- month
### 6. User data protection
Each user can only:
- see their own transactions
- manage their own categories
- access their own dashboard data

# Inpiration
## Problem Statement

Many people struggle to manage their daily income and expenses in a clear and organized way. They often spend money without keeping proper records, which makes it difficult to understand where their money goes. Traditional methods such as writing in notebooks or using spreadsheets can be inconvenient, inconsistent, and hard to review over time. Because of this, users need a simple system that allows them to record transactions, organize them by category, and view a summary of their financial situation in one place.

## Motivation

The motivation for this project comes from real daily life. Students, workers, and even small families often need a simple way to track their money, but many existing finance applications are either too complicated or include too many features that are unnecessary for basic personal use. This project is motivated by the idea of creating a clean and practical expense tracker that focuses only on the essential features: account creation, transaction management, category organization, and financial summary. The goal is to make personal finance tracking easier, more accessible, and more understandable.

## Project Objective

The main objective of this project is to develop a web-based expense tracker that allows users to create their own accounts and manage their personal financial records securely. The system will enable users to add, edit, view, and delete income and expense transactions, create and manage categories, and monitor their total income, total expense, and current balance through a simple dashboard. Another objective is to strengthen practical skills in full-stack development by integrating Next.js for the frontend, Spring Boot for the backend, and PostgreSQL for the database.