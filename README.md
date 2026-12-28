# Basic Banking System

A PHP and MySQL web app for viewing customers, transferring money between them and browsing the transaction history. Built as a project for The Sparks Foundation.

## Features

- Customer list with email addresses and current balances
- Money transfers between customers
- Checks that reject negative, zero and over-balance amounts
- Transaction history with sender, receiver, amount and time

## Built with

PHP, MySQL, HTML and CSS

## Getting started

You need PHP with the `mysqli` extension, and MySQL.

1. Clone the repository:

   ```bash
   git clone https://github.com/priyanshuawas/Basic-Banking-System.git
   ```

2. Create the database. The repository has no SQL file, so this schema is based on the queries in the code:

   ```sql
   CREATE DATABASE banking_system;
   USE banking_system;

   CREATE TABLE customers (
     id INT AUTO_INCREMENT PRIMARY KEY,
     `Name` VARCHAR(100) NOT NULL,
     `E-mail` VARCHAR(150) NOT NULL,
     `Current Balance` DECIMAL(12, 2) NOT NULL
   );

   CREATE TABLE transactions (
     id INT AUTO_INCREMENT PRIMARY KEY,
     `Sender` VARCHAR(100) NOT NULL,
     `Receiver` VARCHAR(100) NOT NULL,
     `Amount` DECIMAL(12, 2) NOT NULL,
     `Date and Time` DATETIME DEFAULT CURRENT_TIMESTAMP
   );

   INSERT INTO customers (`Name`, `E-mail`, `Current Balance`) VALUES
     ('Customer One', 'one@example.com', 5000),
     ('Customer Two', 'two@example.com', 3000);
   ```

3. Set your MySQL username and password in `connection.php`.

4. Rename two files so they match the links in the pages:

   ```bash
   mv "view_customers,php" view_customers.php
   mv transtation_history.php transaction_history.php
   ```

5. Start the app and open <http://localhost:8000>:

   ```bash
   php -S localhost:8000
   ```

## Current limitations

This is a learning project and isn't suitable for real money or data. It has no login, builds SQL queries directly from user input, and doesn't use database transactions for transfers.
