# Library Management API

A RESTful backend API for managing books, authors, library members and loans.

## Tech Stack

- Node.js
- Express
- TypeScript
- PostgreSQL
- Sequelize ORM
- Docker
- Insomnia

## Features

- CRUD operations
- Database relationships
- Book and loan management
- Filtering and sorting
- Error handling and HTTP status codes
- Environment variables for database configuration

## About the Project

This project was developed during my backend development studies at Sundsgården.

The purpose was to gain practical experience in API development, relational databases and object-relational mapping (ORM).

## API Testing

API endpoints were tested using Insomnia. Screenshots are included in the project.

## Getting Started

### Requirements
- Node.js
- Docker Desktop

### Installation

1. Install dependencies:
   `npm install`

2. Copy `.env.example` to `.env`.

3. Start the database:
   `docker compose up -d`

4. Start the API:
   `npm start`

The API runs at http://localhost:3000.

### Known Issues

Two moderate dependency vulnerabilities remain
in the Sequelize dependency tree.
Forced updates were avoided to maintain compatibility.