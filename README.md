# JuanByte Internet Cafe – Session Management System

A simple web-based session management system for an internet cafe, developed to demonstrate REST API integration using JavaScript Fetch API. The application allows an administrator to manage computer sessions and calculate total collected payments through API requests.

## Features

- **View Sessions** – Retrieve and display session records from the API.
- **Add Session** – Create a new session by providing its start time, end time, status, and paid amount.
- **Edit Session** – Update existing session information.
- **Delete Session** – Remove a session record from the API.
- **Calculate Profit** – Calculate and display the total paid amount from all recorded sessions.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- REST API
- Fetch API

## API Integration

The application communicates with a REST API to perform CRUD (Create, Read, Update, Delete) operations.

**API Endpoint:**
```text
https://internet-cafe-api-ron-cada-projects.vercel.app/sessions
```

| HTTP Method | Operation | Description |
|---|---|---|
| GET | Read | Retrieve all session records |
| POST | Create | Add a new session |
| PUT | Update | Modify an existing session |
| DELETE | Delete | Remove a session record |

The JavaScript Fetch API handles HTTP requests and responses, while the retrieved data is dynamically displayed in the HTML table.

## Session Data

Each session contains the following fields:

| Field | Description |
|---|---|
| id | Unique session identifier |
| start_time | Session start time |
| end_time | Session end time |
| status | Current session status (active or completed) |
| paid_amount | Amount paid for the session |

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open the `index.html` file in your browser.
4. Ensure the API endpoint is accessible to retrieve and manage session records.

No additional dependencies or installation are required.

## Project Purpose

This mini project was developed to practice integrating a web application with a REST API, handling asynchronous HTTP requests, and implementing basic CRUD functionality using JavaScript.

## Notes

- Session records are stored through the connected API, not directly in the browser.
- The Calculate Profit feature currently sums all recorded `paid_amount` values, regardless of session status. It represents total recorded payments rather than verified business profit.
- The application uses a simple administrator interface with modal forms for adding and editing sessions.
