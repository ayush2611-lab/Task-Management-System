# Team Task Manager

A full-stack collaborative task management web application where teams can create projects, assign tasks, and track progress — similar to a simplified Trello or Asana.

## Live Demo

> Deploy the app and add your live URL here.

---

## Features

- **User Authentication** — Signup / Login with JWT tokens, secure bcrypt password hashing
- **Project Management** — Create projects, invite members by email, manage roles
- **Task Management** — Create tasks with title, description, priority, due date, and assignee
- **Task Status Tracking** — Move tasks through To Do → In Progress → Done
- **Role-Based Access Control**
  - **Admin** — Full control: create/edit/delete tasks, manage project members
  - **Member** — Can view assigned tasks and update their status only
- **Dashboard** — Overview of total tasks, tasks by status, overdue tasks, tasks per user, and recent activity
- **Responsive UI** — Works on desktop and mobile

---

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 + TypeScript | UI framework |
| Vite | Build tool & dev server |
| Tailwind CSS v4 | Styling |
| shadcn/ui | UI component library |
| TanStack React Query | Server state management |
| Wouter | Client-side routing |
| React Hook Form + Zod | Form validation |
| Recharts | Charts |
| Lucide React | Icons |
| Framer Motion | Animations |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + TypeScript | Runtime |
| Express 5 | HTTP framework |
| PostgreSQL | Database |
| Drizzle ORM | Database ORM |
| JSON Web Tokens (JWT) | Authentication |
| bcryptjs | Password hashing |
| Zod | Request/response validation |
| Pino | Structured logging |
| Orval | OpenAPI code generation |

### Architecture
- **Monorepo** managed with pnpm workspaces
- **OpenAPI-first** — API contract defined in `lib/api-spec/openapi.yaml`, React Query hooks and Zod schemas auto-generated
- **Contract-first validation** — All API inputs and outputs validated against generated Zod schemas

---

## Project Structure

```
├── artifacts/
│   ├── api-server/          # Express REST API
│   │   └── src/
│   │       ├── routes/      # auth, projects, members, tasks, dashboard
│   │       ├── middlewares/ # JWT auth middleware
│   │       └── lib/         # logger
│   └── task-manager/        # React + Vite frontend
│       └── src/
│           ├── pages/       # login, register, dashboard, projects, etc.
│           ├── contexts/    # AuthContext
│           ├── components/  # Layout, ProtectedRoute, UI components
│           └── lib/         # auth token helpers
├── lib/
│   ├── api-spec/            # OpenAPI specification (openapi.yaml)
│   ├── api-client-react/    # Generated React Query hooks
│   ├── api-zod/             # Generated Zod validation schemas
│   └── db/                  # Drizzle ORM schema & client
└── pnpm-workspace.yaml
```

---

## Database Schema

```
users
  id, name, email, password_hash, created_at, updated_at

projects
  id, name, description, created_at, updated_at

project_members         (junction table)
  project_id, user_id, role (admin|member), joined_at

tasks
  id, project_id, title, description,
  status (todo|in_progress|done),
  priority (low|medium|high),
  due_date, assignee_id,
  created_at, updated_at
```

---

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |
| GET | `/api/auth/me` | Get current user (auth required) |
| GET | `/api/users` | List all users (auth required) |

### Projects
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects` | List projects for current user |
| POST | `/api/projects` | Create a project (creator becomes Admin) |
| GET | `/api/projects/:id` | Get project detail with members & stats |
| PUT | `/api/projects/:id` | Update project (Admin only) |
| DELETE | `/api/projects/:id` | Delete project (Admin only) |

### Members
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/members` | List project members |
| POST | `/api/projects/:id/members` | Add member by email (Admin only) |
| DELETE | `/api/projects/:id/members/:userId` | Remove member (Admin only) |

### Tasks
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/tasks` | List tasks (supports filter by status, priority, assignee) |
| POST | `/api/projects/:id/tasks` | Create task (Admin only) |
| GET | `/api/projects/:id/tasks/:taskId` | Get task detail |
| PUT | `/api/projects/:id/tasks/:taskId` | Update task (Admin: full edit; Member: status only) |
| DELETE | `/api/projects/:id/tasks/:taskId` | Delete task (Admin only) |

### Dashboard
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard` | Get stats: totals, by status, overdue, per user, recent activity |

---

## Getting Started (Local Development)

### Prerequisites
- Node.js 20+
- pnpm (`npm install -g pnpm`)
- PostgreSQL database

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/team-task-manager.git
cd team-task-manager
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Set environment variables

Create a `.env` file in the root (or set these in your environment):

```env
DATABASE_URL=postgresql://user:password@localhost:5432/taskmanager
SESSION_SECRET=your-super-secret-jwt-key-change-this-in-production
NODE_ENV=development
```

### 4. Push the database schema

```bash
pnpm --filter @workspace/db run push
```

### 5. Start the API server

```bash
pnpm --filter @workspace/api-server run dev
```

The API will be available at `http://localhost:8080/api`

### 6. Start the frontend

```bash
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/task-manager run dev
```

The frontend will be available at `http://localhost:3000`

---

## Deployment

This app is deployed on **Replit**. To deploy your own instance:

1. Fork/import the repo into [Replit](https://replit.com)
2. Provision a PostgreSQL database (Replit provides one built-in)
3. Set the `SESSION_SECRET` environment variable
4. Click **Deploy**

For **Railway** deployment:
1. Create a new Railway project and connect your GitHub repo
2. Add a PostgreSQL plugin
3. Set environment variables: `DATABASE_URL`, `SESSION_SECRET`, `NODE_ENV=production`
4. Railway will auto-detect and build the project

---

## Demo Accounts

If you seed the database, you can log in with:

| Name | Email | Password | Role |
|------|-------|----------|------|
| Alice Admin | alice@example.com | password123 | Admin |
| Bob Member | bob@example.com | password123 | Member |

---

## Screenshots

> Add screenshots of your app here after deployment.

---

## Submission

- **Live URL:** *(add your deployed URL here)*
- **GitHub Repository:** *(add your GitHub repo URL here)*

---

## License

MIT
