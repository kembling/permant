# Permalist – To-Do List App

A full-stack to-do list where tasks are saved in a PostgreSQL database, so they persist between visits. You can add, edit and complete (delete) tasks.

![Desktop view](screenshots/desktop.png)

## Features

- **Create:** add a new task from the input at the bottom of the list
- **Read:** tasks load from PostgreSQL, ordered by creation
- **Update:** click the pencil to edit a task inline, then the tick to save
- **Delete:** tick the checkbox to complete and remove a task
- Responsive layout that works on desktop and mobile

| Editing a task | Mobile |
| --- | --- |
| ![Edit mode](screenshots/edit-mode.png) | <img src="screenshots/mobile.png" width="260" alt="Mobile view"> |

## Tech Stack

- **Backend:** Node.js, Express, body-parser
- **Database:** PostgreSQL (via `pg`)
- **Templating:** EJS
- **Frontend:** HTML, CSS

## Running Locally

1. **Clone and install**
   ```bash
   git clone https://github.com/kembling/permant.git
   cd permant
   npm install
   ```

2. **Create the database.** In PostgreSQL, create a database called `permalist`, then run `queries.sql` to create the `items` table and sample data.

3. **Configure environment variables.** Copy `.env.example` to `.env` and fill in your PostgreSQL details:
   ```
   PG_USER=postgres
   PG_HOST=localhost
   PG_DATABASE=permalist
   PG_PASSWORD=your_password_here
   PG_PORT=5432
   PORT=3000
   ```

4. **Start the app**
   ```bash
   npm start
   ```
   Then open http://localhost:3000.

## Project Structure

```
├── index.js            # Express server and routes (/, /add, /edit, /delete)
├── queries.sql         # Table schema and seed data
├── views/              # EJS templates
├── public/             # CSS and icons
└── screenshots/        # Images used in this README
```
