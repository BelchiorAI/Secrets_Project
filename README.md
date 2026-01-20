Secrets - Secure Data Vault & Identity Management
A robust, full-stack security application designed to demonstrate industrial-grade authentication patterns. This project serves as a technical showcase for managing sensitive user data using OAuth 2.0, Local Authentication, and Relational Persistence with PostgreSQL.

🚀 Feature Overview
The "Secrets" platform allows users to register and store personal secrets in a secure vault.

Multi-Channel Login: Supports both traditional email/password registration and Google OAuth 2.0.

Data Isolation: Ensures individual user secrets are private and accessible only upon successful authentication.

Anonymous Community Feed: Demonstrates the ability to securely fetch and display anonymous data from other users without compromising identity.

🛠️ Technical Stack
Backend: Node.js, Express.js

Database: PostgreSQL (Relational schema with primary/foreign key constraints)

Authentication: Passport.js (Local Strategy & Google OAuth 2.0 Strategy)

Security & Cryptography: * Bcrypt: Asynchronous salting and hashing for local credential security.

Environment Variables: Secure management of API keys and database credentials via .env.

Package Management: npm

🔐 Security Engineering
1. Hashing & Salting (Bcrypt)
To protect against rainbow table and brute-force attacks, the application never stores passwords in plain text. Every local password is ran through a multi-round salt and hash process before being persisted to PostgreSQL.

2. Identity Management (Passport.js)
The application utilizes Passport middleware to handle session persistence. This ensures that once a user is authenticated—whether through Google or a local form—their session is maintained securely as they navigate the app.

3. Relational Data Modeling
Secrets are tied to specific users in the PostgreSQL database. The application logic ensures that while everyone can see the anonymous "feed" of secrets, only the owner can modify or delete their specific entry.

📁 Project Structure (Current Build)
The project follows a modular structure for clear separation of concerns:

views/: EJS/Frontend templates for the user interface.

partials/: Reusable UI components for consistent design.

public/: Static assets (images, client-side JS).

css/: Custom styling for the application.

index.js: Main entry point and server configuration.

.env: Secure configuration for Client IDs and DB credentials.

⚙️ Setup & Deployment
Clone the Repo: git clone https://github.com/BelchiorAI/Secrets.git

Install Dependencies: npm install

Configure Environment: Create a .env file with your GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, and database credentials.

Database Migration: Initialize your PostgreSQL table using the following schema:

SQL

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(100) UNIQUE,
  password VARCHAR(100),
  google_id VARCHAR(100) UNIQUE,
  secret TEXT
);
Start Application: node index.js
