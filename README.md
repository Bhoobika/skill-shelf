# Skill Shelf – Live Course Finder

Skill Shelf is a responsive full-stack course discovery application that allows users to explore 250 sample courses across six categories. Users can search for courses, apply multiple filters, sort results, and browse paginated course listings.

The application also synchronizes search and filter settings with the URL, allowing users to share or revisit the same course list.

## Live Demo

**Live Application:** https://skill-shelf-4vph.onrender.com

**GitHub Repository:** https://github.com/Bhoobika/skill-shelf

## Application Preview

![Skill Shelf Application Screenshot](screenshots/skill-shelf.png)

## Features

- **Live Search:** Search course titles, summaries, instructors, and tags.
- **Debounced Search:** Uses a 300 ms delay to reduce unnecessary API requests.
- **Multiple Category Filtering:** Select one or more categories simultaneously.
- **Level Filtering:** Filter courses by Beginner, Intermediate, or Advanced level.
- **Sorting:** Sort courses by best match, highest rated, newest, or shortest duration.
- **Pagination:** Browse 12 courses per page with numbered navigation.
- **URL Synchronization:** Search terms, filters, sorting, and page settings are preserved in the URL.
- **Request Cancellation:** Uses AbortController to prevent outdated responses from replacing newer results.
- **Loading and Error States:** Includes loading indicators, skeletons, empty states, and retry handling.
- **Responsive Design:** Adapts to different screen sizes.

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES Modules)
- Node.js
- Express.js
- JSON
- Git and GitHub
- Render

## Project Structure

```text
skill-shelf/
│
├── data/
│   └── courses.seed.json
│
├── public/
│   ├── app.js
│   ├── helpers.mjs
│   ├── index.html
│   └── style.css
│
├── screenshots/
│   └── skill-shelf.png
│
├── test/
│   └── helpers.test.mjs
│
├── .gitignore
├── check-api.mjs
├── package.json
├── package-lock.json
├── README.md
├── requests.http
└── server.js
```

## Installation and Setup

### Prerequisites

- Node.js 22 or newer
- npm
- Git

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/Bhoobika/skill-shelf.git
```

**2. Navigate to the project directory**

```bash
cd skill-shelf
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

**5. Open the application**

Visit:

http://localhost:3000

## API Documentation

### 1. Get Categories

**Endpoint:**

```http
GET /api/categories
```

Returns all available course categories and their course counts.

### 2. Get Courses

**Endpoint:**

```http
GET /api/courses
```

Returns a filtered, sorted, and paginated list of courses.

### Supported Query Parameters

| Parameter | Description |
|---|---|
| `search` | Search course titles, summaries, instructors, or tags |
| `category` | Filter by one or more comma-separated categories |
| `level` | Beginner, Intermediate, or Advanced |
| `sort` | relevance, rating, newest, or shortest |
| `page` | Page number; default is 1 |
| `limit` | Results per page; default is 12, maximum is 48 |

**Example Request:**

```http
GET /api/courses?search=python&category=AI,Development&level=Beginner&page=1&limit=12
```

A successful response contains:

- `items`
- `page`
- `limit`
- `total`
- `totalPages`
- `counts`

Invalid query parameters return HTTP 400 with a JSON error message. Unknown API routes return HTTP 404 with a JSON error.

## Testing

Run the helper unit tests:

```bash
npm test
```

Run the API acceptance checks while the server is running:

```bash
node check-api.mjs
```

Check the deployed API:

```bash
node check-api.mjs https://skill-shelf-4vph.onrender.com
```

For testing delayed API responses:

```bash
npm run slow
```

**Development Test Results:** 17 out of 17 API acceptance checks passed.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing REST APIs using Node.js and Express.js.
- Implementing search, filtering, sorting, and pagination.
- Validating query parameters and handling API errors.
- Working with asynchronous JavaScript and fetch requests.
- Synchronizing frontend state with URL parameters.
- Using debounce and AbortController for efficient search.
- Creating responsive user interfaces.
- Testing API endpoints and application functionality.
- Deploying a full-stack application using Render.

## Author

**Bhoobika B G**

B.E. Computer Science and Engineering (AI & ML)

**GitHub:** https://github.com/Bhoobika

---

*Skill Shelf – Discover courses, explore skills, and keep learning.*