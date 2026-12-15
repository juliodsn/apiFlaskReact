# 📚 Book Management — Flask & React

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)

A full-stack educational application for managing a book catalog through a Python REST API and React interface.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[React UI] -->|Axios and REST| B[Flask API :5001]
    B --> C[SQLAlchemy]
    C --> D[(SQLite)]
```

## 📂 Components

- `api_crud/` — Flask application, book model, resources and integration tests.
- `livros-ui/` — React application, book list and form, and Axios service.

## 🔌 API

The UI uses `http://localhost:5001/api/v1/livros`.

| Method | Route |
| --- | --- |
| GET, POST | /api/v1/livros |
| GET, PUT, DELETE | /api/v1/livros/{id} |

## 🚀 Local development

The backend entry point is `api_crud/app.py` and the Python dependencies are in `api_crud/requirements.txt`. Run it from its directory after setting up a virtual environment and dependencies.

For the frontend, from `livros-ui/`:

```bash
npm install
npm start
```

The legacy Python and JavaScript dependencies need compatibility testing in a clean environment. The original backend uses debug mode and permissive CORS; it is intended for local learning, not public deployment.

## 🧪 Testing

Backend integration tests are in `api_crud/tests/`. The UI includes a React test scaffold; see `npm test`.

## 🛣️ Roadmap

- [ ] Modernize dependency and database initialization.
- [ ] Introduce validated book schemas and predictable errors.
- [ ] Configure frontend API URL through environment settings.
- [ ] Remove generated artifacts from the working tree and use synthetic fixtures.
- [ ] Add catalog analytics and data export.
