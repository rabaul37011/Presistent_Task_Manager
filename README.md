# Python CLI Task Manager

A terminal-based task management application developed using Python. It allows users to organize daily tasks, track their progress, and save task information locally in a JSON file.

This project provides practical exposure to Python fundamentals, including file management, JSON handling, CRUD functionality, data validation, and command-line interaction.

## Features

- Create tasks with a title, description, priority, category, and due date.
- Display all tasks or filter them by pending and completed status.
- Search for tasks using titles, descriptions, or categories.
- Change the status of a task to completed.
- Modify existing task information.
- Remove tasks with a confirmation step.
- Check basic task statistics.
- Automatically store task data in `tasks.json` for future use.

## Technologies

- **Language:** Python 3
- **Libraries:** Python Standard Library (`json`, `pathlib`, `datetime`)
- **Data Storage:** JSON
- No external packages or database setup required.

## Project Structure

```text
todo-cli/
├── main.py          # Main program and interactive menu
├── todo.py          # Task management operations
├── file_handler.py  # JSON data reading and writing
├── tasks.json       # Persistent task storage
├── README.md
└── requirements.txt
```

## Getting Started

Make sure Python 3.6 or later is installed.

Run the application from your terminal:

```bash
python main.py
```

No additional package installation is required.

## Example Menu

```text
========================================
           PYTHON TO-DO MANAGER
========================================

1. Add Task
2. View All Tasks
3. View Pending Tasks
4. View Completed Tasks
5. Search Tasks
6. Mark Task as Completed
7. Update Task
8. Delete Task
9. Task Statistics
0. Exit

Enter your choice: 
```

## Possible Future Improvements

- Add sorting options based on priority and due dates.
- Introduce overdue task reminders.
- Support CSV import and export.
- Improve task organization and editing.
- Build a graphical user interface.

This is a learning/adaptation project.
