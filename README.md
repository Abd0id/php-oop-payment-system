# PHP OOP Payment System

A PHP console application for managing clients, orders, and multiple payment methods (Credit Card, PayPal, Bank Transfer) using object-oriented programming, PDO, and MySQL. It demonstrates clean architecture, UML modeling, and PHP 8.1+ best practices.

> **Project status:** this repository currently contains documentation only; the source code, SQL schema, and diagrams described below are not committed yet. The sections below describe the designed system, and the setup steps will become runnable once the code is pushed.

## Designed features

- Manage clients (create, view)
- Manage orders (create, associate with clients)
- Process payments polymorphically, independent of payment type
- Data persistence with PDO in MySQL
- OOP principles: classes and objects, inheritance and polymorphism, abstract classes and interfaces, encapsulation with validation, custom exceptions
- Separation of concerns (Entity / Service / Repository)
- Optional: interactive console menu and action logging (PSR-3)

## Planned project structure

```
src/
├── Entity/
│   ├── Client.php
│   ├── Order.php
│   ├── Payment.php (abstract)
│   ├── CreditCard.php
│   ├── Paypal.php
│   └── BankTransfer.php
├── Interface/
│   └── PaymentInterface.php
├── Repository/
│   ├── ClientRepository.php
│   ├── OrderRepository.php
│   └── PaymentRepository.php
├── Service/
│   ├── OrderService.php
│   └── PaymentService.php
├── Exception/
│   ├── ValidationException.php
│   └── PaymentException.php
├── Database/
│   └── DatabaseConnection.php
├── Config/
│   └── database.php
└── index.php

docs/
├── class-diagram.png
└── use-case-diagram.png

sql/
└── schema.sql
```

## Requirements

- PHP 8.1+
- MySQL or MariaDB
- PDO extension enabled
- Git

## Installation & setup (once the code is committed)

1. Clone the repository:
   ```bash
   git clone https://github.com/Abd0id/php-oop-payment-system.git
   cd php-oop-payment-system
   ```
2. Configure the database credentials in `src/Config/database.php` (keep real credentials out of version control).
3. Create the database and tables:
   ```bash
   mysql -u your_username -p < sql/schema.sql
   ```
4. Run the application:
   ```bash
   php src/index.php
   ```
