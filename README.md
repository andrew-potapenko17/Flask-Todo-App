# Flask Todo App

A simple task management web application built with Flask and SQLAlchemy.

## Features

- Add new tasks
- View all tasks ordered by creation date
- Update existing tasks
- Delete tasks
- Persistent storage via SQLite database

## Tech Stack

- **Backend:** Python, Flask, Flask-SQLAlchemy
- **Database:** SQLite
- **Frontend:** HTML, CSS (Jinja2 templates)

## Project Structure

```
Flask-Todo-App/
├── app.py               # Main application file
├── instance/
│   └── test.db          # SQLite database (auto-generated)
├── static/
│   └── css/             # Stylesheets
├── templates/
│   ├── index.html       # Main task list view
│   └── update.html      # Task edit view
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.x
- pip

### Installation

1. Clone the repository:

```bash
git clone https://github.com/andrew-potapenko17/Flask-Todo-App.git
cd Flask-Todo-App
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows
```

3. Install dependencies:

```bash
pip install flask flask-sqlalchemy
```

4. Initialize the database and run the app:

```bash
python app.py
```

5. Open your browser and go to `http://127.0.0.1:5000`

## API Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | List all tasks |
| POST | `/` | Create a new task |
| GET | `/update/<id>` | Show edit form for a task |
| POST | `/update/<id>` | Save updated task |
| GET | `/delete/<id>` | Delete a task by ID |

## Database Model

```python
class Todo(db.Model):
    id           = db.Column(db.Integer, primary_key=True)
    content      = db.Column(db.String(200), nullable=False)
    date_created = db.Column(db.DateTime, default=datetime.utcnow)
```

## License

This project is open source and available under the [MIT License](LICENSE).
