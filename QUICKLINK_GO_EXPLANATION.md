# QuickLink: Go Code Working

QuickLink is a URL shortener written mainly with Go's standard library. It
converts a long URL into a short code, stores the mapping in SQLite, and
redirects users to the original URL.

## Main Go Components

- `net/http`: creates the web server and handles HTTP requests.
- `database/sql`: provides the database interface.
- `modernc.org/sqlite`: connects Go to SQLite.
- `encoding/json`: reads JSON requests and creates JSON responses.
- `crypto/rand`: generates secure random short codes.
- `net/url`: validates submitted URLs.
- `embed`: packages the HTML and CSS files inside the Go application.

## Program Flow

1. `main()` reads configuration from environment variables.
2. It creates the data directory and opens `quicklink.db`.
3. `NewStore()` creates the `urls` table if it does not exist.
4. The server registers routes and starts listening, normally on port `8080`.
5. A browser request is processed by the matching handler function.

## Important Go Structures

```go
type Link struct {
    ShortCode  string
    OriginalURL string
    CreatedAt  time.Time
    VisitCount int64
}
```

`Link` represents one shortened URL and its statistics.

```go
type Store struct {
    db *sql.DB
}
```

`Store` holds the database connection. Its methods perform database
operations such as creating, finding, and updating links.

## Creating a Short Link

The browser sends:

```http
POST /api/urls
```

with JSON containing the long URL. The `createURL` handler:

1. Decodes the JSON using `json.Decoder`.
2. Removes extra spaces with `strings.TrimSpace`.
3. Checks the URL using `validateURL`.
4. Calls `store.Create`.
5. Returns the short code and complete short URL as JSON.

The `Create` method generates a random seven-character code using
`crypto/rand`, then inserts it into SQLite. The database primary key prevents
duplicate codes. If a collision occurs, the program tries again up to five
times.

Example response:

```json
{
  "code": "Ab3xY7k",
  "short_url": "http://localhost:8080/Ab3xY7k"
}
```

## Redirecting to the Original URL

When a user visits `GET /{code}`, the `redirect` handler:

1. Reads the code from the request path.
2. Calls `store.Resolve` to find the URL in SQLite.
3. Calls `store.RecordVisit` to increase the visit count.
4. Uses `http.Redirect` with status `302 Found`.

If the code is unknown, the server returns `404 Not Found`.

## Statistics and Health Check

`GET /api/urls/{code}/stats` returns the original URL, creation time, short
code, and visit count.

`GET /health` returns:

```json
{"status": "ok"}
```

This is useful for checking whether the Go server is running.

## Routes

| Route | Go handler | Purpose |
|---|---|---|
| `GET /` | Static file server | Displays the frontend |
| `POST /api/urls` | `createURL` | Creates a short link |
| `GET /{code}` | `redirect` | Redirects to the original URL |
| `GET /api/urls/{code}/stats` | `stats` | Returns link statistics |
| `GET /health` | `health` | Checks server status |

## Go Features Used

- **Structs** organize link and database data.
- **Methods** such as `Create` and `Resolve` attach database behavior to
  `Store`.
- **Interfaces** are used by Go's HTTP server through `http.Handler`.
- **Pointers** allow handlers to use the same `Store` and database connection.
- **Error handling** is explicit: Go checks returned errors using `if err !=
  nil`.
- **Defer** closes the database when `main()` finishes.
- **Environment variables** configure the port and database directory.
- **Embedding** includes frontend files in the compiled application.
- **Parameterized SQL** using `?` safely supplies values to queries.

## Overall Working

```text
Browser submits long URL
        ↓
Go handler decodes and validates JSON
        ↓
Store generates a random code
        ↓
SQLite saves code and original URL
        ↓
Go returns the short URL
        ↓
User opens the short URL
        ↓
Go finds the original URL and updates visits
        ↓
http.Redirect sends the user to the original URL
```

### Short viva explanation

> QuickLink uses Go's `net/http` package to run a web server. The server
> receives a long URL as JSON, validates it, generates a secure random code,
> and stores both values in SQLite through `database/sql`. When the short URL
> is opened, Go retrieves the original URL, increments its visit count, and
> redirects the browser using `http.Redirect`. The program uses structs,
> methods, explicit error handling, environment variables, embedded files, and
> HTTP handlers to implement the complete application.

Your project uses:

Backend: Go 1.22+
Web server/API: Go standard library net/http
Frontend: HTML, CSS, and vanilla JavaScript
Database: SQLite using modernc.org/sqlite
API style: REST-like JSON API
Hosting/deployment: Render
Storage: Local SQLite file (quicklink.db)
Frontend delivery: HTML/CSS embedded directly into the Go executable
Project type: URL shortener
Main files: main.go, web/index.html, web/style.css.