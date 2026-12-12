# TaskMatrix — Enterprise Agile Project Management Platform

**ProDesk IT | Sprint 13 Capstone | Fullstack Development**

> Plan Smarter. Collaborate Better. Deliver Faster.

## 1. Project Overview

TaskMatrix is a full-stack Agile project management platform designed to help software development teams organize projects, assign tasks, track progress, manage deadlines, and collaborate efficiently through a centralized workspace.

Inspired by modern project management platforms such as Jira, Asana, and Trello, TaskMatrix provides an intuitive interface with Kanban boards, task management, team collaboration, role-based access control, and real-time activity updates.

The platform aims to simplify project workflows and improve team productivity through centralized project tracking and collaboration.

## 2. Project Information

- **Project Name:** TaskMatrix
- **Project Type:** Full-Stack Web Application
- **Designated Track:** Fullstack Development
- **Project Category:** SaaS / Agile Project Management
- **Development Duration:** 5 Weeks
- **Architecture:** Modular Monolithic Architecture
- **Project Phase:** Sprint 13 — Planning & Architecture

## 3. Problem Statement

Software development teams often struggle to manage tasks, deadlines, team responsibilities, and project progress across multiple disconnected tools.

TaskMatrix addresses these challenges by providing a centralized platform where teams can create projects, assign responsibilities, monitor task status, and track project activities.

## 4. Project Objectives

- Simplify project and task management.
- Improve team collaboration and accountability.
- Provide visual project progress tracking.
- Manage task priorities and deadlines.
- Implement secure role-based access control.
- Provide real-time activity updates.
- Deliver a responsive and user-friendly interface.

## 5. Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- Tailwind CSS
- Shadcn UI
- React Router
- Axios
- dnd-kit (Drag and Drop)

### Backend
- Node.js
- Express.js
- Mongoose
- JWT Authentication
- bcrypt
- Socket.IO
- REST API

### Database
- MongoDB Atlas

### Development and Deployment
- Git and GitHub
- VS Code
- Postman
- Vercel (Frontend)
- Render (Backend)
- Cloudinary (Optional file storage)

## 6. User Roles

**Workspace Owner**
- Full control over workspace settings.
- Manage workspace members and permissions.
- Create and manage projects.

**Project Manager**
- Create and manage projects.
- Assign tasks to team members.
- Monitor deadlines and project progress.

**Team Member**
- View assigned projects and tasks.
- Update task status.
- Participate in task discussions.
- Track personal responsibilities.

All permissions will be validated on the backend.

## 7. Core Features (Prioritized)

### P0 — Essential MVP Features

1. User registration and login.
2. Secure JWT authentication.
3. Workspace creation and management.
4. Workspace member management.
5. Project creation, editing, viewing, and archiving.
6. Task creation, editing, deletion, and assignment.
7. Drag-and-drop Kanban board.
8. Task status management.
9. Task priorities and due dates.
10. Role-based access control.

### P1 — Important Features

1. Project overview dashboard.
2. Task statistics and progress tracking.
3. Team activity feed.
4. In-app notifications.
5. Search, filtering, and sorting.
6. Responsive mobile interface.
7. Real-time task and activity updates.
8. Task comments and discussions.

### P2 — Advanced Features

1. AI-powered task summaries.
2. AI-generated task suggestions.
3. Advanced project analytics.
4. Email notifications.
5. Advanced reporting.
6. Optional file attachments.

Advanced features will be implemented only after the core MVP is stable.

## 8. Main Application Modules

- Authentication Module
- Workspace Management Module
- Project Management Module
- Task Management Module
- Kanban Board Module
- Team and Role Management Module
- Dashboard and Analytics Module
- Activity and Notification Module
- Real-Time Communication Module
- Optional AI Integration Module

## 9. Database Design

TaskMatrix will use MongoDB Atlas with Mongoose for database management.

The MVP database will contain five core collections:

### 1. Users
Stores user information, email, password hash, profile details, and account timestamps.

### 2. Workspaces
Stores workspace details, owner references, member references, and workspace roles.

### 3. Projects
Stores project information, workspace references, project owners, members, status, and deadlines.

### 4. Tasks
Stores task details, project references, assignees, creators, priorities, statuses, and due dates.

### 5. Comments
Stores task-related comments, author references, and timestamps.

### Entity Relationships

- One user can own multiple workspaces.
- One workspace can contain multiple members.
- One workspace can contain multiple projects.
- One project can contain multiple tasks.
- One user can be assigned multiple tasks.
- One task can contain multiple comments.
- Each comment belongs to one task and one author.

MongoDB ObjectId references will be used to establish relationships between collections.

Workspace and project membership will be checked by backend authorization middleware.

### Database ER Diagram

![TaskMatrix MongoDB ERD](docs/erd.png)

Detailed database schema: `docs/schema.dbml`

## 10. System Architecture

TaskMatrix follows a modular monolithic architecture.

The React frontend communicates with the Express backend through REST APIs. The backend manages authentication, authorization, business logic, and database operations through Mongoose.

MongoDB Atlas stores application data, while Socket.IO supports real-time task and activity updates.

### Architecture Flow

Browser / Mobile Client  
↓  
React + Vite Frontend  
↓  
REST API + JWT Authentication  
↓  
Node.js + Express Backend  
↓  
Mongoose ODM  
↓  
MongoDB Atlas Database

Socket.IO will handle authorized real-time communication between connected users.

## 11. UI/UX Design

The application will follow a modern SaaS dashboard design system.

### Planned Screens

1. Authentication and Registration.
2. Workspace Dashboard.
3. Project Overview.
4. Kanban Board.
5. Task Details View.
6. Team Management.
7. Workspace Settings.

### Responsive Design

- Desktop: Sidebar navigation and multi-column Kanban board.
- Tablet: Compact navigation and horizontally scrollable task columns.
- Mobile: Drawer or bottom navigation and full-screen task details.

The design will include loading states, empty states, validation messages, and error handling.

**Figma Design:** ADD_PUBLIC_FIGMA_LINK_HERE

## 12. API Planning

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | User registration |
| POST | /api/auth/login | User login |
| GET | /api/auth/me | Current user |
| GET/POST | /api/workspaces | List/Create workspaces |
| GET/PATCH | /api/workspaces/:workspaceId | View/Update workspace |
| GET/POST | /api/projects | List/Create projects |
| GET/PATCH/DELETE | /api/projects/:projectId | Project operations |
| GET/POST | /api/projects/:projectId/tasks | List/Create tasks |
| GET/PATCH/DELETE | /api/tasks/:taskId | Task operations |
| GET/POST | /api/tasks/:taskId/comments | Task comments |
| GET | /api/dashboard/summary | Dashboard statistics |
| GET | /api/activity | Activity feed |

Protected routes will require JWT authentication and appropriate workspace/project permissions.

## 13. Security and Non-Functional Requirements

- Secure password hashing using bcrypt.
- JWT-based authentication.
- Backend-enforced role permissions.
- Request validation and sanitization.
- Protected API endpoints.
- Workspace-level data isolation.
- Secure environment variable management.
- CORS configuration and rate limiting.
- Centralized API error handling.
- Responsive desktop, tablet, and mobile interface.
- Database indexing for frequently queried fields.

## 14. Development Roadmap

| Sprint | Planned Work |
|---|---|
| Sprint 13 | PRD, UI/UX Wireframes, ERD and Architecture |
| Sprint 14 | MVP Foundation, Authentication and Workspace |
| Sprint 15 | CRUD Operations, Projects, Tasks and Kanban |
| Sprint 16 | Real-Time Updates, Notifications and UX Polish |
| Sprint 17 | Testing, Security, CI/CD and Deployment |

## 15. Out of Scope for MVP

To prevent scope creep, the following features are not part of the initial MVP:

- Video conferencing.
- Complex enterprise billing.
- Advanced AI automation.
- Gantt charts and resource planning.
- Third-party enterprise integrations.

These may be considered after successful MVP completion.

## 16. Project Documentation

- `README.md` — Product Requirements Document.
- `Prompts.md` — AI architectural queries and planning decisions.
- `docs/erd.png` — MongoDB Entity Relationship Diagram.
- `docs/schema.dbml` — Database schema.
- `docs/FIGMA_WIREFRAME_GUIDE.md` — UI/UX design specifications.

## 17. Project Status

**Current Status:** Sprint 13 — Planning and Architecture Phase.

The application is currently in the blueprint stage. Functional implementation will begin in Sprint 14.

## 18. Author

**Niranjan Kumar**  
Fullstack Developer  
ProDesk IT — Capstone Sprint 13

GitHub Repository:  
https://github.com/Niranjankumar6108/Prodesk_IT_Sprint_13_Capstone_TaskMatrix

---

**TaskMatrix — Plan Smarter. Collaborate Better. Deliver Faster.**
