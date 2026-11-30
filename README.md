🎬 Películas (Movies) 

Relational Database & SQL Portfolio

A foundational relational database project demonstrating structural design, schema creation, data seeding, and advanced querying capabilities in SQL.

🛠️ Tech Stack & Skills Highlight
Database Management System (DBMS): Relational SQL (MySQL / PostgreSQL compatible)
Core Concepts: Entity-Relationship Modeling, Primary/Foreign Keys, Data Types, Seed Data Insertion.
Querying: Complex SELECT statements, filtering (WHERE), logical operators (AND, OR), date comparisons, and numeric evaluations.

📊 Database Architecture
The database is structured around a relational model containing 3 core entities (Tables) with defined attributes, data types, and primary/foreign key constraints.

(Reference ER Diagram / Table Schema)

Database Schema
Tablas: <br>
![image](https://github.com/Matias-Alanis/TP-Base_Datos/assets/111240990/7d0ec20f-653e-4b58-8e17-125c37199a74)


🚀 Key Implementation Steps
Database Initialization: Created a structured relational database named Películas.
Schema Definition: Designed 3 normalized tables, establishing appropriate data types (VARCHAR, INT, DATE, etc.) and enforcing primary keys.
Data Seeding: Populated the tables with a robust dataset of 15 structured records per table to test queries thoroughly.


🔍 SQL Query Portfolio & Capabilities
This project features a suite of targeted SQL queries demonstrating data retrieval capabilities across multiple parameters:

Temporal Filtering (Date/Year Ranges)
* Retrieve movies released from 2010 onwards.
* Query legacy titles released before 2010.
* Filter specific releases for the year 2024.
* Categorical Filtering (Genres)
* Isolate catalog items by specific genres: Horror, Comedy, and Action.
* Complex Multi-Condition Queries (Logical Operators)
* Filter movies released before 2022 that belong to the Comedy genre (AND).
* Query top-tier content featuring a 5-star rating vs. low-performing assets (under 3 stars).
* Combine conditions: Action movies with a star rating $\ge$ 4.
* Director Demographics & Metadata Queries
* Filter director pools by age brackets (e.g., ages 25 to 40, and German directors older than 35).
* Exact-match string queries (e.g., finding directors named "José").
* Geographic filtering by origin country (Argentina, England, Germany).


