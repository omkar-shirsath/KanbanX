# 🗂️ KanbanX

**KanbanX** is a full-stack, real-time Kanban board application for teams to manage tasks visually. It features drag-and-drop boards, automation rules, JWT authentication, live collaboration via WebSockets, and a sleek dark/light theme.

---

## 📸 Features

- 🔐 **Authentication** — Secure JWT-based signup & login with hashed passwords (bcrypt)
- 📋 **Kanban Boards** — Create multiple boards, columns, and cards per workspace
- 🖱️ **Drag & Drop** — Smooth drag-and-drop task reordering within and across columns
- ⚡ **Real-Time Collaboration** — Live updates powered by Socket.io
- 🤖 **Automation Rules** — Configure trigger-based automation workflows on boards
- 🌙 **Dark / Light Theme** — Persistent theme toggle using `next-themes`
- 📝 **Task Detail Sidebar** — Rich task details with metadata, labels, assignees, and due dates
- 📱 **Responsive Design** — Works on desktop and mobile

---

## 🏗️ Project Structure

```
KanbanX/
├── backend/          # Node.js + Express REST API
├── frontend/         # React + TypeScript + Vite (main UI)
├── client/           # React + JavaScript + Vite (alternative UI)
└── socket/           # Socket.io real-time server
```

---

## 🛠️ Tech Stack

### Backend (`/backend`)
| Technology | Purpose |
|---|---|
| Node.js + Express | REST API server |
| MongoDB + Mongoose | Database & ODM |
| JSON Web Tokens (JWT) | Authentication |
| bcryptjs | Password hashing |
| dotenv | Environment config |
| CORS | Cross-origin requests |
| cookie-parser | Cookie-based auth |

### Frontend (`/frontend`)
| Technology | Purpose |
|---|---|
| React 19 + TypeScript | UI framework |
| Vite 7 | Build tool & dev server |
| Tailwind CSS v4 | Utility-first styling |
| Radix UI | Accessible UI primitives |
| `@hello-pangea/dnd` | Drag-and-drop |
| React Router v7 | Client-side routing |
| next-themes | Dark/light theme |
| Lucide React | Icon library |
| React Toastify / Sonner | Notifications |

### Socket Server (`/socket`)
| Technology | Purpose |
|---|---|
| Socket.io v4 | Real-time WebSocket server |
| Express | HTTP layer |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- [MongoDB](https://www.mongodb.com/) instance (local or [Atlas](https://www.mongodb.com/atlas))
- npm

---

### 1. Clone the Repository

```bash
git clone https://github.com/omkar-shirsath/KanbanX.git
cd KanbanX
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend/` directory:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

Start the backend server:

```bash
npm start
```

> The API server will run at `http://localhost:8000`

---

### 3. Frontend Setup (`/frontend` — Main UI)

```bash
cd frontend
npm install
npm run dev
```

> The frontend dev server will run at `http://localhost:5173`

---

### 4. Socket Server Setup

```bash
cd socket
npm install
npm start
```

> The Socket.io server will run at `http://localhost:3000`

---

### 5. Client Setup (`/client` — Alternative UI, optional)

```bash
cd client
npm install
npm run dev
```

> Runs at `http://localhost:5174` (or next available port)

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/users/register` | Register a new user |
| POST | `/users/login` | Login and receive JWT |
| GET | `/boards` | Get all boards for the user |
| POST | `/boards` | Create a new board |
| GET | `/boards/:id` | Get a single board |
| DELETE | `/boards/:id` | Delete a board |
| POST | `/columns` | Create a column on a board |
| PUT | `/columns/:id` | Update a column |
| DELETE | `/columns/:id` | Delete a column |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |

---

## 📁 Environment Variables

### `/backend/.env`

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Port for the Express server | `8000` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/kanbanx` |
| `JWT_SECRET` | Secret key for signing JWTs | `supersecretkey123` |

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "feat: add your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👤 Author

Built with ❤️ — feel free to reach out or open an issue!
