# wdbPlus API 2.0 Documentation

This document provides a basic overview of the wdb+ API v2 endpoints.

## API Server
The base URL for the API is: `https://wdbplus.instance/exist/edoc/api/v2`

---

## Endpoints

### Annotations

Endpoints for managing full text annotations.

#### `POST /annotations`
- **Summary:** Add a new full text annotation.
- **Description:** Create a new full text annotation; return its location when successful. Note: 1. no checks are performed and multiple requests will create multiple entries. 2. This creates full text annotations only. Changes to the file, including entity markup, must be made using → `PATCH /resources/{id}`.

#### `GET /annotations/{annotation}`
- **Summary:** Get annotation by ID.
- **Parameters:**
  - `annotation` (path): The ID of the annotation.

#### `PUT /annotations/{annotation}`
- **Summary:** Update an annotation.
- **Parameters:**
  - `annotation` (path): The ID of the annotation.

#### `DELETE /annotations/{annotation}`
- **Summary:** Delete an annotation.
- **Parameters:**
  - `annotation` (path): The ID of the annotation.

#### `GET /annotations/forFile/{id}`
- **Summary:** List of annotations related to a file.
- **Parameters:**
  - `id` (path): The ID of the file.

---

### Projects

Operations on wdb+ projects.

#### `GET /projects`
- **Summary:** List all projects.

#### `POST /projects`
- **Summary:** Create a project without specifying an ID.
- **Description:** Create a project with the meta data provided while auto-generating the ID.

#### `GET /projects/{ed}`
- **Summary:** Get project contents by ID.
- **Parameters:**
  - `ed` (path): The ID of the project.

#### `DELETE /projects/{ed}`
- **Summary:** Delete project.
- **Parameters:**
  - `ed` (path): The ID of the project.

#### `PUT /projects/{ed}`
- **Summary:** Create project with given ID.
- **Description:** This creates a new or updates an existing project with the ID given as ed and the necessary meta data in the request body.
- **Parameters:**
  - `ed` (path): The ID of the project.

#### `GET /projects/{ed}/nav`
- **Summary:** Get project navigation.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `If-Modified-Since` (header)

---

### Entities

Operations on entities.

#### `GET /entities`
- **Summary:** Query entities in global registry.
- **Parameters:**
  - `q` (query): query or filter by name / title.
  - `type` (query): The type of entity (`per`, `pla`, `org`, `bib`, `evt`).
  - `start` (query): from which position in a list to start (1-based).

#### `POST /entities`
- **Summary:** Create a global entity without specifying an ID.

#### `GET /entities/{entity}`
- **Summary:** Get details of entity.
- **Parameters:**
  - `entity` (path): The ID of the entity.

#### `PUT /entities/{entity}`
- **Summary:** Create a global entity specifying an ID.
- **Parameters:**
  - `entity` (path): The ID of the entity.

#### `DELETE /entities/{entity}`
- **Summary:** Delete global entity.
- **Parameters:**
  - `entity` (path): The ID of the entity.

#### `GET /entities/project/{ed}`
- **Summary:** Query entities in a project’s registry.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `q` (query): query or filter by name / title.
  - `type` (query): The type of entity.
  - `start` (query): from which position in a list to start (1-based).

#### `POST /entities/project/{ed}`
- **Summary:** Create an entity with a project without specifying an ID.
- **Parameters:**
  - `ed` (path): The ID of the project.

#### `GET /entities/project/{ed}/{entity}`
- **Summary:** Get details of project entity.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `entity` (path): The ID of the entity.

#### `PUT /entities/project/{ed}/{entity}`
- **Summary:** Create a project entity specifying an ID.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `entity` (path): The ID of the entity.

#### `DELETE /entities/project/{ed}/{entity}`
- **Summary:** Delete project entity.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `entity` (path): The ID of the entity.

#### `GET /entities/refs/{entity}`
- **Summary:** List projects referring to an entity.
- **Parameters:**
  - `entity` (path): The ID of the entity.
  - `start` (query): from which position in a list to start (1-based).

#### `GET /entities/refs/project/{ed}/{entity}`
- **Summary:** List texts in a project referring to an entity.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `entity` (path): The ID of the entity.
  - `start` (query): from which position in a list to start (1-based).

#### `GET /entities/refs/resource/{id}/{entity}`
- **Summary:** List all fragments in a text containing a reference to an entity.
- **Parameters:**
  - `id` (path): The ID of the resource.
  - `entity` (path): The ID of the entity.
  - `start` (query): from which position in a list to start (1-based).

---

### Resources

Operations on resources (usually texts).

#### `GET /resources/{id}`
- **Summary:** Get resource by ID.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `PUT /resources/{id}`
- **Summary:** Create or update a file.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `PATCH /resources/{id}`
- **Summary:** Change a fragment from a file.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `HEAD /resources/{id}`
- **Summary:** Preflight request.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `OPTIONS /resources/{id}`
- **Summary:** Preflight request.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `DELETE /resources/{id}`
- **Summary:** delete a file.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `GET /resources/{id}/views`
- **Summary:** List views for a file.
- **Parameters:**
  - `id` (path): The ID of the resource.

#### `GET /resources/{id}/views/{view}`
- **Summary:** Get resource as represented by view.
- **Parameters:**
  - `id` (path): The ID of the resource.
  - `view` (path): The ID of the view to be invoked.
  - `If-Modified-Since` (header).

#### `GET /resources/byPid/{pid}`
- **Summary:** Return our ID for a external PID.
- **Parameters:**
  - `pid` (path): The externally defined persistend ID of a file.

---

### Search

Full text search.

#### `GET /search/ft/project/{ed}`
- **Summary:** List files in project containing text.
- **Parameters:**
  - `ed` (path): The ID of the project.
  - `q` (query): query or filter by name / title.
  - `start` (query): from which position in a list to start (1-based).

#### `GET /search/ft/resource/{id}`
- **Summary:** List fragments in file containing text.
- **Parameters:**
  - `id` (path): The ID of the resource.
  - `q` (query): query or filter by name / title.
  - `start` (query): from which position in a list to start (1-based).


