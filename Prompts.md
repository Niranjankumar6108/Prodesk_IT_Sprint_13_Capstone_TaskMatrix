# TaskMatrix — AI Prompts & Architecture Decisions

**Project:** TaskMatrix  
**Program:** ProDesk IT — Sprint 13 Capstone  
**Track:** Fullstack Development  
**Author:** Niranjan Kumar  
**Phase:** Planning & Architecture

---

## 1. Project Overview

TaskMatrix is a full-stack Agile project management platform that helps teams manage workspaces, projects, tasks, deadlines, team members, and collaboration through a centralized dashboard.

The platform includes role-based access control, Kanban task management, project progress tracking, and real-time updates.

## 2. Final Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- Tailwind CSS
- Shadcn UI
- React Router
- Axios
- dnd-kit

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

### Deployment and Development
- Git and GitHub
- VS Code
- Postman
- Vercel (Frontend)
- Render (Backend)
- Cloudinary (Optional file storage)

## 3. AI Prompt 1 — Product Requirements Document

**Prompt:**

Act as a senior SaaS product manager. Design a comprehensive Product Requirements Document for TaskMatrix, an Agile project management platform inspired by Jira, Asana, and Trello.

Include:
- Problem statement and proposed solution.
- Target users and user personas.
- Product objectives.
- Functional requirements.
- Non-functional requirements.
- MVP features and priorities.
- User roles and permissions.
- Future enhancements.
- Five-week development roadmap.

**Decision:**

TaskMatrix will focus on workspace management, project organization, task assignment, Kanban boards, and team collaboration.

## 4. AI Prompt 2 — System Architecture

**Prompt:**

Act as a senior full-stack software architect. Design a scalable modular monolithic architecture for TaskMatrix using React, Vite, Node.js, Express.js, MongoDB Atlas, Mongoose, JWT, and Socket.IO.

Explain:
- Frontend and backend responsibilities.
- REST API communication.
- Authentication and authorization.
- Database connectivity.
- Real-time communication.
- Error handling.
- Security considerations.
- Deployment architecture.

**Decision:**

The application will use a React frontend communicating with an Express REST API. Mongoose will manage MongoDB operations, JWT will authenticate users, and Socket.IO will provide authorized real-time updates.

## 5. AI Prompt 3 — MongoDB Database Design

**Prompt:**

Act as a MongoDB database architect. Design a normalized and maintainable MongoDB data model for an Agile project management platform.

Create five collections:
1. Users
2. Workspaces
3. Projects
4. Tasks
5. Comments

Include:
- Collection fields and data types.
- MongoDB ObjectId references.
- Relationships between collections.
- Validation rules.
- Indexing strategy.
- Example document structures.
- Data access and authorization considerations.

**Decision:**

The MVP will use five core collections with ObjectId references. Workspace membership and project access will be validated by backend authorization logic.

## 6. AI Prompt 4 — API Design

**Prompt:**

Act as a backend API architect. Plan RESTful API endpoints for TaskMatrix using Node.js and Express.js.

Include endpoints for:
- Authentication.
- User profiles.
- Workspaces.
- Workspace members.
- Projects.
- Tasks.
- Task comments.
- Dashboard statistics.
- Activity feeds.

Specify HTTP methods, route patterns, request responsibilities, authentication requirements, and authorization rules.

**Decision:**

The backend will follow REST conventions and use protected routes for workspace and project resources.

## 7. AI Prompt 5 — Authentication and Authorization

**Prompt:**

Design a secure authentication and role-based access control system for TaskMatrix using Express.js, JWT, bcrypt, and MongoDB.

Include:
- User registration.
- Secure password hashing.
- Login and token generation.
- Authentication middleware.
- Workspace-level roles.
- Project permissions.
- Protected routes.
- Error handling and security best practices.

**Decision:**

Passwords will be hashed using bcrypt. JWT will identify authenticated users. Backend middleware will enforce workspace-level and project-level permissions.

## 8. AI Prompt 6 — UI/UX Design

**Prompt:**

Act as a senior SaaS UI/UX designer. Create a modern, responsive design plan for TaskMatrix.

Plan these screens:
- Login and registration.
- Workspace dashboard.
- Project overview.
- Kanban board.
- Task details.
- Team management.
- Workspace settings.

Include desktop, tablet, and mobile layouts, navigation, reusable components, typography, color palette, empty states, loading states, and error states.

**Decision:**

The UI will use a clean SaaS dashboard layout with sidebar navigation, clear task cards, responsive Kanban columns, and consistent design components.

## 9. AI Prompt 7 — Kanban Board

**Prompt:**

Design a Kanban task management workflow for TaskMatrix with drag-and-drop support.

Include:
- To Do, In Progress, Review, and Done columns.
- Task cards.
- Priority indicators.
- Due dates.
- Assignees.
- Drag-and-drop behavior.
- Task status validation.
- Backend synchronization.
- Real-time board updates.

**Decision:**

The Kanban board will use dnd-kit. Task status changes will be persisted through backend APIs and shared through authorized Socket.IO events.

## 10. AI Prompt 8 — Real-Time Collaboration

**Prompt:**

Design a secure real-time collaboration system for TaskMatrix using Socket.IO and Express.js.

Include:
- Workspace rooms.
- Project rooms.
- Task update events.
- Comment notifications.
- Activity updates.
- User authorization.
- Connection management.
- Event validation.

**Decision:**

Socket.IO will support real-time task and activity updates. Users will only receive events for workspaces and projects they are authorized to access.

## 11. AI Prompt 9 — Security and Performance

**Prompt:**

Act as an application security architect. Identify security and performance requirements for TaskMatrix.

Include:
- Password security.
- JWT validation.
- Role-based authorization.
- Input validation.
- Data isolation.
- CORS.
- Rate limiting.
- Secure environment variables.
- Database indexes.
- Centralized error handling.

**Decision:**

Security checks will be enforced on the backend. Sensitive configuration will be stored in environment variables, and database queries will be scoped to authorized resources.

## 12. AI Prompt 10 — Development Roadmap

**Prompt:**

Act as a technical project manager. Break TaskMatrix into a five-week development roadmap with realistic milestones.

Include:
- Sprint 13 planning and architecture.
- Sprint 14 MVP foundation.
- Sprint 15 project and task management.
- Sprint 16 real-time integration and UI polish.
- Sprint 17 testing and deployment.

**Decision:**

Development will follow an incremental delivery approach. Each sprint will build on the previous sprint, with the core MVP prioritized before advanced features.

## 13. Final Architecture Decisions

| Area | Final Decision |
|---|---|
| Architecture | Modular Monolithic |
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Authentication | JWT + bcrypt |
| Real-time | Socket.IO |
| UI | Tailwind CSS + Shadcn UI |
| Drag and Drop | dnd-kit |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |

## 14. Sprint 13 Scope

Sprint 13 is limited to planning, requirements, architecture, database design, and UI/UX documentation.

Functional implementation will begin in Sprint 14.

## 15. Future Enhancements

- AI-powered task summaries.
- AI task recommendations.
- Advanced analytics.
- Email notifications.
- File attachments.
- Advanced reporting.

---

**Project:** TaskMatrix  
**Tagline:** Plan Smarter. Collaborate Better. Deliver Faster.  
**Prepared by:** Niranjan Kumar  
**ProDesk IT — Sprint 13 Capstone**
