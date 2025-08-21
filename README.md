# 🎬 MovieVerse — Your Ultimate Movie App


## 📌 Introduction

MovieVerse is a full-stack **MERN** (MongoDB, Express.js, React.js, Node.js) application designed to provide a rich movie-browsing experience similar to IMDb. Users can explore detailed movie info, watch trailers, read and write reviews, and manage their favorite movie list — all in one sleek interface.

---

## 🚀 Features

* 🔐 User authentication (Sign Up / Sign In)
* ⭐ Add/remove movies from a personal favorites list
* 📝 Write, view, and delete movie reviews
* 🔍 Search for movies, TV series, and people
* 🌗 Light and Dark theme support
* 🎞️ View cast information and trailers

---

## 🛠️ Tech Stack

### 🌐 Frontend

| Technology                                  | Description                                         |
| ------------------------------------------- | --------------------------------------------------- |
| [React](https://reactjs.org/)               | UI library for building interactive user interfaces |
| [Material UI](https://mui.com/)             | UI component library for React                      |
| [SwiperJS](https://swiperjs.com/)           | Modern touch slider                                 |
| [React Router v6](https://reactrouter.com/) | Declarative routing for React                       |
| [Formik](https://formik.org/)               | Forms in React made easy                            |
| [Yup](https://github.com/jquense/yup)       | Schema builder for form validation                  |
| [Axios](https://axios-http.com/)            | HTTP client for API requests                        |

### 🌐 Backend

| Technology                                                 | Description                       |
| ---------------------------------------------------------- | --------------------------------- |
| [Node.js](https://nodejs.org/)                             | JavaScript runtime                |
| [Express.js](https://expressjs.com/)                       | Web framework for Node.js         |
| [MongoDB](https://www.mongodb.com/)                        | NoSQL database                    |
| [Mongoose](https://mongoosejs.com/)                        | MongoDB ODM for Node.js           |
| [Express Validator](https://express-validator.github.io/)  | Middleware for request validation |
| [JsonWebToken](https://www.npmjs.com/package/jsonwebtoken) | Token-based authentication        |
| [Axios](https://axios-http.com/)                           | API communication from the server |

---

## ⚙️ Getting Started

### 📥 Clone the Repository

```bash
git clone https://github.com/MehraDevesh2022/MovieVerse.git
cd MovieVerse
```

---

### 🔧 Setup the Backend

1. Navigate to the server directory and install dependencies:

```bash
cd server
npm install
```

2. Create a `.env` file in the `server` directory and add the following environment variables:

```env
MONGODB_URL=your_mongo_connection_string
PORT=5000
TOKEN_SECRET_KEY=your_jwt_secret_key
TMDB_BASE_URL=https://api.themoviedb.org/3/
TMDB_KEY=your_tmdb_api_key
```

🔑 **Get your API keys:**

* [TMDB API Key](https://www.themoviedb.org/documentation/api)
* [MongoDB Connection String](https://docs.mongodb.com/guides/server/drivers/)

---

### 🧩 Setup the Frontend

1. Navigate to the client directory and install dependencies:

```bash
cd ../client
npm install
```

---

## ▶️ Running the App

### Start the Backend

```bash
cd server
npm start
```

### Start the Frontend

```bash
cd ../client
npm start
```

🖥️ Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue to discuss changes or submit a pull request.

---
