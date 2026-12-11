# Movie Recommender System

A full-stack movie web app where users can create an account, browse popular movies, filter them by title and rating, and add their own favourite movies for other users to see.

![movie](https://user-images.githubusercontent.com/36986708/56849007-32302800-68ef-11e9-8c48-aecef65463c0.gif)

> Built in 2022 as a project for **CSE470: Software Engineering** at BRAC University.

---

## Features

- **Accounts**: sign up and sign in. Passwords are hashed with bcrypt, and sign-in returns a JWT.
- **Browse movies**: popular movies are loaded from [The Movie Database (TMDB)](https://www.themoviedb.org/) API, with posters, descriptions and star ratings.
- **Filtering**: search movies by title and set a minimum rating.
- **Add a movie**: users post a movie with its title, director, genre, description, rating and a poster image.
- **Edit and delete movies**: through the REST API.
- **Image uploads**: posters are uploaded with Multer and served from `/uploads`.

---

## Tech Stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 16, React Router, Reactstrap, Bootstrap 4, Material-UI, Axios |
| Backend  | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth     | bcrypt, JSON Web Tokens (JWT) |
| Uploads  | Multer |
| External | TMDB API |

---

## Architecture

```
React frontend  (localhost:3000)
   │
   ├──► TMDB API ................ popular movies
   │
   └──► Express REST API  (localhost:3001/api)
            │
            ├── routes/       → URL to controller mapping
            ├── controllers/  → request handling
            └── models/       → Mongoose schemas
                     │
                     ▼
                 MongoDB (movies database)
```

### A note on MVC

The project was meant to follow the **Model-View-Controller (MVC)** pattern. The version in this repository only follows it in part:

- The backend does separate **models** (`models/`), **controllers** (`controllers/`) and **routes** (`routes/`).
- The **view** layer is a separate React app, and the server-side `views/` folder is unused.
- The frontend fetches movies straight from TMDB instead of going through a backend controller and model.
- Some responsibilities are mixed. For example, `MoviesController.js` also contains a leftover login method.

A clean MVC version would send all data through the Express controllers and keep each concern in its own layer.

---

## API Endpoints

Base URL: `http://localhost:3001/api`

### Movies
| Method | Endpoint            | Description |
|--------|---------------------|-------------|
| GET    | `/movies/list`      | List all movies |
| POST   | `/movies/new`       | Add a movie (multipart form with an `image` field) |
| GET    | `/movies/:id`       | Get one movie |
| PUT    | `/movies/?id=<id>`  | Update a movie |
| DELETE | `/movies/?id=<id>`  | Delete a movie |

### Users
| Method | Endpoint          | Description |
|--------|-------------------|-------------|
| GET    | `/users/list`     | List all users |
| POST   | `/users/signup`   | Register (`name`, `email`, `username`, `password`) |
| POST   | `/users/signin`   | Sign in (`username`, `password`); returns a JWT |
| GET    | `/users/:id`      | Get one user |
| PUT    | `/users/:id`      | Update a user |
| DELETE | `/users/:id`      | Delete a user |

---

## Project Structure

```
Movie-Recommender-System/
├── backend/
│   ├── index.js              # Express server entry point (port 3001)
│   ├── config.js             # JWT secret
│   ├── routes/
│   │   ├── api.js            # Movie routes
│   │   └── users.js          # User routes
│   ├── controllers/
│   │   ├── MoviesController.js
│   │   └── UsersController.js
│   ├── models/
│   │   ├── Movies.js
│   │   ├── Users.js
│   │   └── SessionSchema.js
│   ├── handlers/
│   │   └── multer.js         # Image upload settings
│   ├── uploads/              # Uploaded posters
│   ├── movies.json           # Sample movie data
│   └── new_movies.json       # Sample movie data (TMDB format)
│
└── frontend/
    └── src/
        ├── App.js
        ├── routes.js         # Client-side routes
        └── components/
            ├── Welcome/      # Landing page
            ├── Login/
            ├── Signup/
            ├── Home/         # Movie list, cards, filters, add/edit movie, ratings
            ├── Header/
            ├── Footer/
            └── NotFound/
```

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) and npm. The dependencies date from 2019, so Node 10–12 works best; newer versions may need upgraded packages.
- [MongoDB](https://www.mongodb.com/try/download/community) running locally on port `27017`
- A free [TMDB API key](https://developer.themoviedb.org/docs/getting-started)

### 1. Clone the repository
```bash
git clone https://github.com/muntasirrb/Movie-Recommender-System.git
cd Movie-Recommender-System
```

### 2. Start MongoDB and import sample data (optional)
```bash
mongod
mongoimport --db movies --collection movies --file backend/movies.json
```

### 3. Run the backend
```bash
cd backend
npm install
npm start
```
The API runs at `http://localhost:3001`.

### 4. Run the frontend
In a new terminal:
```bash
cd frontend
npm install
npm start
```
The app opens at `http://localhost:3000`.

> To use your own TMDB key, replace the `api_key` value in `Home.js`, `List.js`, `MoviesList.js` and `MoviesListWellcome.js` under `frontend/src/components/Home/`.

---

## Known Limitations

- Only partly follows MVC (see [A note on MVC](#a-note-on-mvc)).
- "Recommendations" are TMDB's popular movies with title and rating filters. There is no personalised recommendation algorithm yet, and the genre filter does not filter.
- The TMDB API key and the JWT secret are hard-coded instead of read from environment variables.
- API URLs are hard-coded to `localhost`.
- API routes are not protected by the JWT, so anyone can add, edit or delete movies.
- No automated tests beyond the Create React App defaults.

### Possible Improvements
- Move TMDB calls into the backend to complete the MVC structure
- Content-based or collaborative filtering using user ratings and genres
- Let users rate movies and keep watchlists
- Protect write routes with JWT middleware
- Move secrets and URLs into `.env` files

---

## Course Information

- **Course:** CSE470 – Software Engineering
- **Institution:** BRAC University
- **Year:** 2022
