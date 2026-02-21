# Movie Management API

A RESTful CRUD API for managing movies using Go and Gorilla Mux router. This project demonstrates building a production-ready API with in-memory storage.

## Features

- ✅ RESTful API endpoints (GET, POST, PUT, DELETE)
- ✅ Gorilla Mux router for dynamic URL routing
- ✅ JSON request/response handling
- ✅ In-memory storage with pre-populated sample data
- ✅ Proper HTTP status codes
- ✅ Error handling

## Project Structure

```
movie_management/
├── main.go                              # Main API server
├── go.mod                               # Go module dependencies
├── go.sum                               # Dependency checksums
├── EXPLANATION_BANGLA.go                # Detailed code explanation in Bangla
├── DETAILED_EXPLANATION_BANGLA.md       # Complete guide in Bangla
├── .gitignore                           # Git ignore file for Go projects
└── README.md                            # This file
```

## API Endpoints

### 1. Get All Movies
```bash
GET /movies
```

**Response (200 OK):**
```json
[
  {
    "id": "1",
    "isbn": "978-0111111111",
    "title": "The Dark Knight",
    "director": {
      "firstname": "Christopher",
      "lastname": "Nolan"
    }
  },
  ...
]
```

### 2. Get Single Movie by ID
```bash
GET /movies/{id}
```

**Response (200 OK):**
```json
{
  "id": "1",
  "isbn": "978-0111111111",
  "title": "The Dark Knight",
  "director": {
    "firstname": "Christopher",
    "lastname": "Nolan"
  }
}
```

**Response (404 Not Found):**
```json
{
  "error": "Movie not found"
}
```

### 3. Create New Movie
```bash
POST /movies
Content-Type: application/json

{
  "isbn": "978-0444444444",
  "title": "Interstellar",
  "director": {
    "firstname": "Christopher",
    "lastname": "Nolan"
  }
}
```

**Response (201 Created):**
```json
{
  "id": "7823451",
  "isbn": "978-0444444444",
  "title": "Interstellar",
  "director": {
    "firstname": "Christopher",
    "lastname": "Nolan"
  }
}
```

### 4. Update Existing Movie
```bash
PUT /movies/{id}
Content-Type: application/json

{
  "isbn": "978-0111111111",
  "title": "The Dark Knight Rises",
  "director": {
    "firstname": "Christopher",
    "lastname": "Nolan"
  }
}
```

**Response (200 OK):**
Updated movie object in JSON format

### 5. Delete Movie
```bash
DELETE /movies/{id}
```

**Response (204 No Content):**
No body returned

---

## Prerequisites

- Go 1.21 or higher
- Git (for version control)

## Installation

1. **Clone the repository:**
```bash
git clone git@github.com:morakib/movie_management.git
cd movie_management
```

2. **Download dependencies:**
```bash
go mod download
go mod tidy
```

3. **Run the server:**
```bash
go run main.go
```

The server will start on `http://localhost:8000`

## Testing with cURL

### Get All Movies
```bash
curl http://localhost:8000/movies
```

### Get Specific Movie
```bash
curl http://localhost:8000/movies/1
```

### Create New Movie
```bash
curl -X POST http://localhost:8000/movies \
  -H "Content-Type: application/json" \
  -d '{
    "isbn": "978-0555555555",
    "title": "The Prestige",
    "director": {
      "firstname": "Christopher",
      "lastname": "Nolan"
    }
  }'
```

### Update Movie
```bash
curl -X PUT http://localhost:8000/movies/1 \
  -H "Content-Type: application/json" \
  -d '{
    "isbn": "978-0111111111",
    "title": "The Dark Knight Rises",
    "director": {
      "firstname": "Christopher",
      "lastname": "Nolan"
    }
  }'
```

### Delete Movie
```bash
curl -X DELETE http://localhost:8000/movies/1
```

## Data Models

### Movie
```go
type Movie struct {
    ID       string   `json:"id"`       // Auto-generated random ID
    Isbn     string   `json:"isbn"`     // ISBN code
    Title    string   `json:"title"`    // Movie title
    Director Director `json:"director"` // Director information
}
```

### Director
```go
type Director struct {
    Firstname string `json:"firstname"` // Director's first name
    Lastname  string `json:"lastname"`  // Director's last name
}
```

## Sample Data

The API comes pre-populated with 3 sample movies:

1. **The Dark Knight** (ID: 1)
   - Director: Christopher Nolan
   - ISBN: 978-0111111111

2. **Inception** (ID: 2)
   - Director: Christopher Nolan
   - ISBN: 978-0222222222

3. **The Matrix** (ID: 3)
   - Director: Lana Wachowski
   - ISBN: 978-0333333333

## Dependencies

- **[Gorilla Mux](https://github.com/gorilla/mux)** - A powerful HTTP router and URL matcher for building Go web servers

## HTTP Status Codes Used

| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Successful GET/PUT request |
| 201 | Created | Successful POST request (resource created) |
| 204 | No Content | Successful DELETE request |
| 400 | Bad Request | Invalid JSON in request body |
| 404 | Not Found | Movie with given ID doesn't exist |

## Architecture

```
HTTP Request
    ↓
Gorilla Mux Router
    ↓
Route Matching (/movies, /movies/{id}, etc.)
    ↓
Handler Function (getMovies, getMovie, etc.)
    ↓
In-Memory Storage (movies slice)
    ↓
JSON Response
```

## Learning Resources (বাংলায় শিখুন)

This repository includes detailed documentation in Bangla:

- **EXPLANATION_BANGLA.go** - Line-by-line code explanation with Bangla comments
- **DETAILED_EXPLANATION_BANGLA.md** - Complete API guide with detailed explanations

## Future Enhancements

- [ ] Add a real database (PostgreSQL/MongoDB)
- [ ] Add authentication (JWT tokens)
- [ ] Add request validation
- [ ] Add pagination for GET /movies
- [ ] Add search/filter functionality
- [ ] Add Swagger/OpenAPI documentation
- [ ] Add unit tests

## License

This project is open source and available under the MIT License.

## Author

Morakib - [@morakib](https://github.com/morakib)

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

Made with ❤️ using Go and Gorilla Mux
