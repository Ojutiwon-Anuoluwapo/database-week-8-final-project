# Library Management System Database

This project implements a relational database schema for a Library Management System using MySQL. It includes tables for books, authors, categories, members, and loans, with proper normalization and real-world relationships.

## Features

- Structured tables for books, authors, members, categories, and loans.
- Demonstrates one-to-many and many-to-many relationships.
- Uses PRIMARY KEY, FOREIGN KEY, NOT NULL, and UNIQUE constraints.
- Real-world design suitable for a basic library system.

## Database Schema Overview

| Table Name         | Purpose                                   |
|--------------------|-------------------------------------------|
| authors            | Stores author details                     |
| books              | Stores book information                   |
| members            | Records library members                   |
| categories         | Catalogs book categories                  |
| books_authors      | Links books and authors (many-to-many)    |
| books_categories   | Links books and categories (many-to-many) |
| loans              | Tracks book loans to members              |

## Relationships

- One-to-many:
  - Members can have many loans.
  - Books can be loaned many times.
- Many-to-many:
  - Books can have multiple authors and categories.
  - Authors and categories can relate to multiple books.

## How to Use

1. Open MySQL Workbench or another MySQL client.
2. Copy the accompanying `.sql` file contents into your SQL editor.
3. Execute the script to create the `LibraryDB` database and all tables.
4. Use `USE LibraryDB;` before adding or viewing data.

## Example: Adding a Loan Record
INSERT INTO loans (book_id, member_id, loan_date)
VALUES (1, 1, '2025-09-24');
