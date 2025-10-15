# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple task management web application built with Go, using HTMX for dynamic interactivity without writing JavaScript. The application follows a server-side rendering approach where the backend returns HTML fragments that HTMX swaps into the DOM.

## Development Commands

**Run the application:**
```bash
go run main.go
```
The server will start on http://localhost:3000

**Build the application:**
```bash
go build -o go-to-do
```

**Install dependencies:**
```bash
go mod download
```

## Architecture

### Single-File Application Structure
The entire backend logic resides in `main.go` (~140 lines). This is a monolithic design suitable for small applications:

- **Database**: SQLite with a single `tasks` table (id, title, completed)
- **Router**: chi/v5 for HTTP routing and middleware
- **Templates**: Go's html/template package for server-side rendering
- **Global State**: `db` and `tmpl` are package-level variables initialized in main()

### HTMX Integration
The frontend uses HTMX (loaded from CDN in index.html) to make the application feel like a single-page app:

- **No JavaScript required**: All interactivity is handled via HTMX attributes
- **HTML Fragments**: Server endpoints return partial HTML templates that HTMX swaps into the page
- **Template Pattern**: Each action has a corresponding partial template (e.g., `task-item.html`)

### Request Flow
1. User action triggers HTMX (e.g., checkbox toggle)
2. HTMX sends HTTP request (PUT, POST, DELETE)
3. Handler updates database and renders partial template
4. HTMX receives HTML fragment and swaps it into the DOM

### HTTP Endpoints
- `GET /` - Returns full page (index.html)
- `GET /tasks` - Returns list of tasks (tasks.html template)
- `POST /tasks` - Creates task, returns single task HTML (task-item.html)
- `PUT /tasks/{id}/toggle` - Toggles completion, returns updated task HTML
- `DELETE /tasks/{id}` - Deletes task, returns 200 OK (HTMX removes element)

### Template Architecture
Three template files work together:

1. **index.html**: Full page layout with form and container div
2. **tasks.html**: Loops through tasks array, delegates to task-item.html
3. **task-item.html**: Renders single task with HTMX attributes for toggle/delete

All templates are parsed at startup with `template.ParseGlob("templates/*.html")`.

## Key Implementation Details

- **Database Path**: SQLite database created at `./tasks.db` relative to execution directory
- **Template Rendering**: Uses `ExecuteTemplate()` to render specific templates by name
- **URL Parameters**: chi's `URLParam()` extracts route parameters like `{id}`
- **Form Values**: Standard `r.FormValue()` for POST data
- **Toggle Logic**: Uses SQL `NOT completed` to flip boolean state in database

## Testing the Application

Since there are no automated tests, manual testing workflow:

1. Start the server: `go run main.go`
2. Open browser to http://localhost:3000
3. Test add task, toggle completion, delete task
4. Check `tasks.db` directly if needed: `sqlite3 tasks.db "SELECT * FROM tasks;"`
