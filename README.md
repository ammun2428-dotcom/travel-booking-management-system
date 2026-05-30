# Travel Booking Management System

## Project Overview

The Travel Booking Management System is a SQL-based database project designed to manage travel reservations efficiently. The system stores information about users, destinations, bookings, and payments while providing meaningful reports and analytics for travel management.

This project demonstrates database design, table relationships, joins, aggregate functions, views, filtering, grouping, and reporting using SQL.

---

## Features

- User Management
- Destination Management
- Booking Management
- Payment Tracking
- Travel Analytics
- Frequent Traveler Identification
- Destination Popularity Analysis
- Spending Analysis
- Travel Summary View

---

## Database Schema

### Users
Stores traveler information.

| Column | Description |
|----------|-------------|
| user_id | Unique user ID |
| user_name | User name |

### Destinations
Stores destination details.

| Column | Description |
|----------|-------------|
| destination_id | Unique destination ID |
| destination_name | Destination name |

### Bookings
Stores booking information.

| Column | Description |
|----------|-------------|
| booking_id | Unique booking ID |
| user_id | References Users |
| destination_id | References Destinations |
| booking_date | Date of booking |

### Payments
Stores payment details.

| Column | Description |
|----------|-------------|
| payment_id | Unique payment ID |
| booking_id | References Bookings |
| amount | Payment amount |

---

## SQL Concepts Used

- CREATE TABLE
- INSERT INTO
- PRIMARY KEY
- FOREIGN KEY
- INNER JOIN
- LEFT JOIN
- GROUP BY
- ORDER BY
- HAVING
- Aggregate Functions
  - COUNT()
  - SUM()
- CASE Statement
- Views
- Filtering with WHERE
- Pattern Matching using LIKE

---

## Reports Implemented

### 1. Total Bookings per Destination
Displays the number of bookings for each destination.

### 2. Top 5 Most Visited Destinations
Ranks destinations based on booking count.

### 3. Users Who Never Booked Tickets
Identifies registered users without any bookings.

### 4. Traveler Classification
Classifies users as:
- Frequent Traveler
- Rare Traveler

### 5. Bookings Within a Date Range
Filters bookings between selected dates.

### 6. Beach Destination Search
Finds destinations containing the keyword "Beach".

### 7. Payment Range Analysis
Displays payments within a specified amount range.

### 8. Frequent Travelers and High Spenders
Identifies users with:
- Multiple bookings
- High total spending

### 9. Travel Summary View
Provides a consolidated view of:
- User Name
- Destination
- Booking Date
- Payment Amount

---

## Travel Summary View

```sql
CREATE VIEW Travel_Summary AS
SELECT
    user_table.user_name,
    destination_table.destination_name,
    booking_table.booking_date,
    payment_table.amount
FROM Users AS user_table
JOIN Bookings AS booking_table
    ON user_table.user_id = booking_table.user_id
JOIN Destinations AS destination_table
    ON booking_table.destination_id = destination_table.destination_id
JOIN Payments AS payment_table
    ON booking_table.booking_id = payment_table.booking_id;v
