# Todo REST API

Architecture for a simple todo management API

## Components

### API Layer
**Responsibility**: Handle HTTP requests and responses
**Technology**: FastAPI
**Files**: main.py, api/routes.py, api/dependencies.py, api/models.py
**Dependencies**: Business Logic

### Business Logic
**Responsibility**: Implement business rules and workflows
**Technology**: Python
**Files**: services/todo_service.py, models/todo.py
**Dependencies**: Data Layer

### Data Layer
**Responsibility**: Handle data storage and retrieval
**Technology**: In-memory (MVP), Database (production)
**Files**: repositories/todo_repository.py, database.py
**Dependencies**: None

### Testing
**Responsibility**: Ensure code quality and correctness
**Technology**: pytest
**Files**: tests/test_api.py, tests/test_services.py, tests/test_repositories.py, tests/conftest.py
**Dependencies**: API Layer, Business Logic, Data Layer

## API Endpoints

### `GET /todos`
Get all todo items
*Returns: List[Todo]*
*Authentication: Optional*

### `POST /todos`
Create a new todo item
*Returns: Todo*
*Authentication: Required*

### `GET /todos/{id}`
Get a specific todo item
*Returns: Todo*
*Authentication: Optional*

### `PUT /todos/{id}`
Update a todo item
*Returns: Todo*
*Authentication: Required*

### `DELETE /todos/{id}`
Delete a todo item
*Returns: None*
*Authentication: Required*

## Data Model

### Todo
- `id`: int (primary key, auto-increment)
- `title`: str (required, max_length=200)
- `description`: str (optional, max_length=1000)
- `completed`: bool (default: False)
- `created_at`: datetime (auto-generated)
- `updated_at`: datetime (auto-updated)

## Dependencies
- fastapi>=0.104.0
- uvicorn[standard]>=0.24.0
- pydantic>=2.5.0
- pytest>=7.4.0
