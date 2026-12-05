# 🎬 MovieExplorer

A responsive movie and TV show discovery application built with **React.js** and the **TVMaze API**.

Users can browse shows, search for specific titles, and view detailed information in an interactive modal.

## 🚀 Live Demo

[movie-explorer-eight-blond.vercel.app](https://movie-explorer-eight-blond.vercel.app/).

## 📌 Features

* 🏠 Responsive Home Page
* 🎬 Movie/TV Show listing
* 🔍 Search shows by title
* ⭐ Display show ratings
* 📅 Display release year
* 🖼️ Show poster images
* 📖 View detailed show information
* 🪟 Interactive details modal
* ❌ Close modal using the close button or outside click
* 📱 Fully responsive design
* ⏳ Loading state
* ⚠️ Error handling

## 🛠️ Technologies Used

* **React.js**
* **JavaScript (ES6+)**
* **CSS3**
* **React Router**
* **TVMaze API**
* **Vite**
* **Git & GitHub**

## 🌐 API

This project uses the free [TVMaze API](https://www.tvmaze.com/api).

### Endpoints Used

Get all shows:

```text
https://api.tvmaze.com/shows
```

Search shows:

```text
https://api.tvmaze.com/search/shows?q={query}
```

## 📂 Project Structure

```text
movie-explorer/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── MovieCard.jsx
│   │   └── MovieModal.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── Movies.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .gitignore
├── index.html
├── package.json
└── README.md
```

## ⚙️ Installation & Setup

Clone the repository:

```bash
git clone https://github.com/1804091Sadia/movie-explorer.git
```

Navigate to the project directory:

```bash
cd movie-explorer
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL shown in the terminal, usually:

```text
http://localhost:5173
```

## 📱 Responsive Design

The application is designed to work across:

* 📱 Mobile devices
* 📲 Tablets
* 💻 Laptops
* 🖥️ Desktop screens

## 📄 License

Released under the [MIT License](LICENSE). Show data comes from the [TVMaze API](https://www.tvmaze.com/api), which has its own terms.

## 👩‍💻 Author

**Sadia Islam Nova**

GitHub: [1804091Sadia](https://github.com/1804091Sadia)

---

© 2026 MovieExplorer
