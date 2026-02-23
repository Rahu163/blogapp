# 📝 React Blog App

A simple and modern **Blog Application** built with **React** and **React Router**.
Users can create, view, and delete blog posts. The project demonstrates routing, custom hooks, API calls, and component-based architecture.

---

# 🚀 Features

- View all blogs
- Read individual blog posts
- Create a new blog
- Delete a blog
- Custom data fetching hook
- Client-side routing
- Responsive modern UI
- Loading and error handling

---

# 🛠️ Tech Stack

- **React**
- **React Router DOM**
- **JavaScript (ES6+)**
- **CSS**
- **JSON Server (Mock Backend)**

---

# 📂 Project Structure

```
src
│
├── App.js
├── index.js
├── index.css
│
├── components
│   ├── Navbar.js
│   ├── BlogList.js
│   ├── BlogDetails.js
│   ├── Create.js
│   └── NotFound.js
│
└── hooks
    └── useFetch.js
```

---

# ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/react-blog-app.git
```

2. Navigate to the project

```bash
cd react-blog-app
```

3. Install dependencies

```bash
npm install
```

---

# ▶️ Running the App

Start the React app:

```bash
npm start
```

Start the mock backend (JSON Server):

```bash
npx json-server --watch data/db.json --port 8000
```

App runs on:

```
http://localhost:3000
```

API runs on:

```
http://localhost:8000/blogs
```

---

# 📄 Pages

### Home

Displays all blog posts.

### Create

Form to add a new blog.

### Blog Details

Shows the selected blog and allows deletion.

### 404 Page

Displayed when a route does not exist.

---

# 🔁 Custom Hook

### useFetch

Handles:

- Fetching API data
- Loading state
- Error handling
- Cleanup with AbortController

Example:

```javascript
const { data, isPending, error } = useFetch(url);
```

---

# 📚 What I Learned

- React component architecture
- React Router navigation
- Building custom hooks
- Fetching API data
- CRUD operations
- Managing loading and error states

---

# 🔮 Future Improvements

- Edit blog feature
- Authentication
- Dark mode toggle
- Database integration (MongoDB / Firebase)
- Deploy to Vercel / Netlify

---

# 👨‍💻 Author

Rahul

---

# 📜 License

This project is open-source and available under the MIT License.
