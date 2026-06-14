# CLAUDE.md — FlowTask

> This file is the single source of truth for the FlowTask project.
> Every feature, screen, data model, API route, component, and behaviour is documented here.
> Claude must read this file fully before writing any code, making any change, or answering any architecture question.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Folder Structure](#3-folder-structure)
4. [Environment Variables](#4-environment-variables)
5. [Database Schema](#5-database-schema)
6. [API Routes](#6-api-routes)
7. [Feature Specifications](#7-feature-specifications)
8. [Frontend Architecture](#8-frontend-architecture)
9. [State Management](#9-state-management)
10. [Authentication & Authorization](#10-authentication--authorization)
11. [Offline Support](#11-offline-support)
12. [Real-time & WebSockets](#12-real-time--websockets)
13. [AI Integration](#13-ai-integration)
14. [Notifications & Reminders](#14-notifications--reminders)
15. [Integrations](#15-integrations)
16. [UI & Design System](#16-ui--design-system)
17. [Progressive Disclosure](#17-progressive-disclosure)
18. [Error Handling](#18-error-handling)
19. [Performance](#19-performance)
20. [Testing](#20-testing)
21. [Deployment](#21-deployment)
22. [Phase-wise Build Plan](#22-phase-wise-build-plan)

---

## 1. Project Overview

**App name:** FlowTask  
**Tagline:** Plan, focus, and flow — everything in one place.  
**Type:** Full-stack SaaS web app (MERN)  
**Target users:** Developers, students, freelancers, and small teams who find Todoist too limited and Notion too heavy.

### Core philosophy

- **Progressive disclosure** — starts as a dead-simple list, reveals power features as the user grows into them.
- **Zero context-switching** — tasks, calendar, Pomodoro, habits, and notes all live in one tab.
- **AI-first, not AI-bolted-on** — AI understands your tasks and helps plan your day, not just generate text.
- **Calm by default, powerful on demand** — clean UI that never overwhelms.

### What we take from competitors (and what we fix)

| Source | What we take | What we fix |
|---|---|---|
| Todoist | Natural language input, P1–P4 priority, labels, reliable offline | No calendar, no Pomodoro — we add both |
| Notion | Multi-view (list/board/table), rich task notes, drag-and-drop | Too heavy/complex — we ship opinionated defaults |
| TickTick | Pomodoro timer, habit streaks, Eisenhower matrix, calendar time-blocking | Feature overload — we use progressive disclosure |
| Any.do | Tasks + calendar in one view, calm design, shared lists, location reminders | Too simple for power users — we scale with the user |
| All | AI is bolted on | AI woven into daily planning and task flow |

---

## 2. Tech Stack

### Backend
- **Runtime:** Node.js (v20+)
- **Framework:** Express.js
- **Database:** MongoDB (via Mongoose ODM)
- **Authentication:** JWT (access token 15m + refresh token 7d), stored in httpOnly cookies
- **Real-time:** Socket.io
- **Job queue:** Bull + Redis (reminders, AI jobs, recurring tasks)
- **File storage:** Cloudinary (task attachments)
- **Email:** Nodemailer + Gmail SMTP (or Resend for production)
- **AI:** Anthropic Claude API (`claude-sonnet-4-6`)
- **Natural language parsing:** Custom parser + chrono-node (date parsing)
- **Validation:** Zod (shared between frontend and backend)
- **Logging:** Winston

### Frontend
- **Framework:** React 18 (Vite)
- **Routing:** React Router v6
- **State:** Zustand (global) + React Query (server state)
- **Styling:** Tailwind CSS v3
- **Drag and drop:** @dnd-kit/core
- **Rich text editor:** Tiptap (task notes/descriptions)
- **Calendar:** react-big-calendar
- **Charts:** Recharts (productivity stats)
- **Markdown:** react-markdown
- **Date handling:** date-fns
- **Offline:** Service Worker (Workbox) + IndexedDB (idb)
- **Notifications:** web-push (PWA) + browser Notification API

### DevOps
- **Monorepo structure:** `/client` and `/server` in one repo
- **Package manager:** npm workspaces
- **Environment:** dotenv
- **Version control:** Git + GitHub
- **CI/CD:** GitHub Actions
- **Hosting:** Railway (backend + Redis) + Vercel (frontend)
- **CDN:** Cloudinary for assets

---

## 3. Folder Structure

```
flowtask/
├── client/                          # React frontend
│   ├── public/
│   │   ├── manifest.json            # PWA manifest
│   │   └── sw.js                    # Service worker (Workbox)
│   ├── src/
│   │   ├── api/                     # Axios instances + all API calls
│   │   │   ├── axiosInstance.js     # Base axios with interceptors
│   │   │   ├── tasks.api.js
│   │   │   ├── habits.api.js
│   │   │   ├── projects.api.js
│   │   │   ├── auth.api.js
│   │   │   ├── ai.api.js
│   │   │   └── integrations.api.js
│   │   ├── components/
│   │   │   ├── ui/                  # Reusable design system components
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Input.jsx
│   │   │   │   ├── Modal.jsx
│   │   │   │   ├── Badge.jsx
│   │   │   │   ├── Tooltip.jsx
│   │   │   │   ├── Dropdown.jsx
│   │   │   │   ├── Avatar.jsx
│   │   │   │   ├── ProgressBar.jsx
│   │   │   │   ├── Skeleton.jsx
│   │   │   │   └── Toast.jsx
│   │   │   ├── layout/
│   │   │   │   ├── Sidebar.jsx
│   │   │   │   ├── Header.jsx
│   │   │   │   ├── MobileNav.jsx
│   │   │   │   └── AppShell.jsx
│   │   │   ├── tasks/
│   │   │   │   ├── TaskInput.jsx         # Natural language quick-add bar
│   │   │   │   ├── TaskItem.jsx          # Single task row
│   │   │   │   ├── TaskDetail.jsx        # Right-panel task detail drawer
│   │   │   │   ├── TaskList.jsx          # List view
│   │   │   │   ├── TaskBoard.jsx         # Kanban board view
│   │   │   │   ├── TaskTable.jsx         # Table/spreadsheet view
│   │   │   │   ├── TaskCalendar.jsx      # Calendar view
│   │   │   │   ├── EisenhowerMatrix.jsx  # 2x2 urgency/importance grid
│   │   │   │   ├── SubtaskList.jsx       # Nested subtasks
│   │   │   │   ├── TaskLabels.jsx        # Label picker
│   │   │   │   ├── PriorityPicker.jsx    # P1–P4 selector
│   │   │   │   ├── DueDatePicker.jsx     # Date + time picker
│   │   │   │   ├── RecurringPicker.jsx   # Recurrence rule builder
│   │   │   │   ├── AttachmentUploader.jsx
│   │   │   │   └── TaskComments.jsx      # Collaboration comments
│   │   │   ├── projects/
│   │   │   │   ├── ProjectSidebar.jsx
│   │   │   │   ├── ProjectHeader.jsx
│   │   │   │   ├── ProjectSettings.jsx
│   │   │   │   └── ProjectMemberList.jsx
│   │   │   ├── habits/
│   │   │   │   ├── HabitCard.jsx
│   │   │   │   ├── HabitTracker.jsx
│   │   │   │   ├── HabitStreak.jsx
│   │   │   │   └── HabitGraph.jsx        # GitHub-style contribution graph
│   │   │   ├── pomodoro/
│   │   │   │   ├── PomodoroTimer.jsx
│   │   │   │   ├── PomodoroSettings.jsx
│   │   │   │   └── SessionHistory.jsx
│   │   │   ├── planner/
│   │   │   │   ├── WeeklyPlanner.jsx     # Drag tasks to time blocks
│   │   │   │   ├── DailyMoment.jsx       # Morning planning flow
│   │   │   │   └── TimeBlock.jsx
│   │   │   ├── ai/
│   │   │   │   ├── AISuggestionBar.jsx   # "Here's your plan for today"
│   │   │   │   ├── AIChatDrawer.jsx      # Ask AI about your tasks
│   │   │   │   └── AIRescheduleModal.jsx
│   │   │   ├── stats/
│   │   │   │   ├── StatsOverview.jsx
│   │   │   │   ├── WeeklyChart.jsx
│   │   │   │   ├── FocusTimeChart.jsx
│   │   │   │   └── HabitCompletionGrid.jsx
│   │   │   └── notifications/
│   │   │       ├── NotificationBell.jsx
│   │   │       └── NotificationList.jsx
│   │   ├── hooks/
│   │   │   ├── useTasks.js
│   │   │   ├── useProjects.js
│   │   │   ├── useHabits.js
│   │   │   ├── usePomodoro.js
│   │   │   ├── useNLP.js              # Natural language parser hook
│   │   │   ├── useOffline.js          # Offline queue management
│   │   │   ├── useSocket.js           # Socket.io connection
│   │   │   ├── useNotifications.js
│   │   │   └── useAuth.js
│   │   ├── pages/
│   │   │   ├── Inbox.jsx              # All tasks, no project filter
│   │   │   ├── Today.jsx              # Due today + overdue
│   │   │   ├── Upcoming.jsx           # Next 7 days
│   │   │   ├── Project.jsx            # Single project page
│   │   │   ├── Planner.jsx            # Weekly calendar planner
│   │   │   ├── Habits.jsx             # Habit tracker page
│   │   │   ├── Stats.jsx              # Productivity dashboard
│   │   │   ├── Search.jsx             # Global search
│   │   │   ├── Settings.jsx           # User settings
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── NotFound.jsx
│   │   ├── store/                     # Zustand stores
│   │   │   ├── useAuthStore.js
│   │   │   ├── useUIStore.js          # Sidebar open, active view, theme
│   │   │   ├── useOfflineStore.js     # Pending sync queue
│   │   │   └── usePomodoroStore.js
│   │   ├── utils/
│   │   │   ├── nlpParser.js           # Natural language task parser
│   │   │   ├── dateHelpers.js
│   │   │   ├── priorityHelpers.js
│   │   │   ├── recurringHelpers.js
│   │   │   ├── offlineQueue.js        # IndexedDB queue for offline ops
│   │   │   └── constants.js
│   │   ├── lib/
│   │   │   └── queryClient.js         # React Query client config
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env
│   ├── vite.config.js
│   └── package.json
│
├── server/                            # Express backend
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js                  # MongoDB connection
│   │   │   ├── redis.js               # Redis connection
│   │   │   ├── cloudinary.js
│   │   │   └── socket.js              # Socket.io setup
│   │   ├── models/
│   │   │   ├── User.model.js
│   │   │   ├── Task.model.js
│   │   │   ├── Project.model.js
│   │   │   ├── Label.model.js
│   │   │   ├── Habit.model.js
│   │   │   ├── HabitLog.model.js
│   │   │   ├── PomodoroSession.model.js
│   │   │   ├── Comment.model.js
│   │   │   ├── Notification.model.js
│   │   │   ├── Integration.model.js
│   │   │   └── RefreshToken.model.js
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── tasks.routes.js
│   │   │   ├── projects.routes.js
│   │   │   ├── labels.routes.js
│   │   │   ├── habits.routes.js
│   │   │   ├── pomodoro.routes.js
│   │   │   ├── comments.routes.js
│   │   │   ├── notifications.routes.js
│   │   │   ├── ai.routes.js
│   │   │   ├── search.routes.js
│   │   │   ├── stats.routes.js
│   │   │   ├── integrations.routes.js
│   │   │   └── webhooks.routes.js
│   │   ├── controllers/
│   │   │   ├── auth.controller.js
│   │   │   ├── tasks.controller.js
│   │   │   ├── projects.controller.js
│   │   │   ├── labels.controller.js
│   │   │   ├── habits.controller.js
│   │   │   ├── pomodoro.controller.js
│   │   │   ├── comments.controller.js
│   │   │   ├── notifications.controller.js
│   │   │   ├── ai.controller.js
│   │   │   ├── search.controller.js
│   │   │   ├── stats.controller.js
│   │   │   └── integrations.controller.js
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js      # JWT verify
│   │   │   ├── role.middleware.js      # Project role guard
│   │   │   ├── rateLimit.middleware.js
│   │   │   ├── validate.middleware.js  # Zod schema validation
│   │   │   ├── upload.middleware.js    # Multer + Cloudinary
│   │   │   └── error.middleware.js     # Global error handler
│   │   ├── services/
│   │   │   ├── nlp.service.js         # Natural language parser
│   │   │   ├── ai.service.js          # Claude API calls
│   │   │   ├── reminder.service.js    # Bull job scheduling
│   │   │   ├── recurring.service.js   # Recurring task generation
│   │   │   ├── email.service.js       # Nodemailer
│   │   │   ├── push.service.js        # Web push notifications
│   │   │   ├── sync.service.js        # Offline delta sync
│   │   │   └── integration.service.js # GitHub, Slack, GCal
│   │   ├── jobs/
│   │   │   ├── reminder.job.js        # Fire task reminders
│   │   │   ├── recurring.job.js       # Create recurring task instances
│   │   │   ├── aiPlan.job.js          # Morning AI daily plan
│   │   │   └── digest.job.js          # Weekly summary email
│   │   ├── utils/
│   │   │   ├── apiResponse.js         # Standardised response helpers
│   │   │   ├── AppError.js            # Custom error class
│   │   │   ├── catchAsync.js          # Async error wrapper
│   │   │   ├── recurringRules.js      # RRULE helpers
│   │   │   └── constants.js
│   │   ├── validations/               # Zod schemas
│   │   │   ├── task.schema.js
│   │   │   ├── project.schema.js
│   │   │   ├── habit.schema.js
│   │   │   └── auth.schema.js
│   │   ├── app.js                     # Express app setup
│   │   └── index.js                   # Entry point
│   ├── .env
│   └── package.json
│
├── shared/                            # Shared between client + server
│   └── validations/                   # Zod schemas used on both sides
│
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── package.json                       # Workspace root
└── CLAUDE.md                          # This file
```

---

## 4. Environment Variables

### Server (`server/.env`)

```env
# App
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:5173

# MongoDB
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/flowtask

# JWT
JWT_ACCESS_SECRET=your_access_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Redis
REDIS_URL=redis://localhost:6379

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your@gmail.com
EMAIL_PASS=your_app_password
EMAIL_FROM=FlowTask <no-reply@flowtask.app>

# AI
ANTHROPIC_API_KEY=your_anthropic_key

# Web Push
VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key
VAPID_EMAIL=mailto:your@email.com

# Integrations
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
SLACK_CLIENT_ID=
SLACK_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

### Client (`client/.env`)

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
VITE_VAPID_PUBLIC_KEY=your_vapid_public_key
```

---

## 5. Database Schema

### User

```js
{
  _id: ObjectId,
  name: String,                          // required
  email: String,                         // required, unique, lowercase
  password: String,                      // bcrypt hashed, select: false
  avatar: String,                        // Cloudinary URL
  timezone: String,                      // default: 'Asia/Kolkata'
  theme: { type: String, enum: ['light','dark','system'], default: 'system' },
  weekStartsOn: { type: Number, default: 1 }, // 0=Sun, 1=Mon
  dailyPlanningTime: String,             // '08:00' — when to send AI plan
  pomodoroSettings: {
    workDuration: { type: Number, default: 25 },    // minutes
    shortBreak: { type: Number, default: 5 },
    longBreak: { type: Number, default: 15 },
    longBreakAfter: { type: Number, default: 4 },   // sessions
    autoStartBreaks: { type: Boolean, default: false },
    autoStartPomodoros: { type: Boolean, default: false },
    sound: { type: String, default: 'bell' }
  },
  notificationPreferences: {
    email: { type: Boolean, default: true },
    push: { type: Boolean, default: true },
    dueSoonMinutes: { type: Number, default: 30 },  // remind N mins before due
    dailyDigest: { type: Boolean, default: true },
    weeklyReport: { type: Boolean, default: true }
  },
  pushSubscription: Object,              // Web Push subscription object
  onboardingStep: { type: Number, default: 0 }, // 0-5 progressive disclosure
  isEmailVerified: { type: Boolean, default: false },
  emailVerifyToken: String,
  passwordResetToken: String,
  passwordResetExpires: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Project

```js
{
  _id: ObjectId,
  name: String,                          // required
  description: String,
  color: String,                         // hex color for sidebar dot
  icon: String,                          // emoji or icon name
  owner: { type: ObjectId, ref: 'User' },
  members: [{
    user: { type: ObjectId, ref: 'User' },
    role: { type: String, enum: ['owner','admin','member','viewer'], default: 'member' },
    joinedAt: Date
  }],
  isArchived: { type: Boolean, default: false },
  isInbox: { type: Boolean, default: false },  // system inbox project per user
  defaultView: { type: String, enum: ['list','board','table','calendar'], default: 'list' },
  sortOrder: { type: String, enum: ['manual','dueDate','priority','createdAt'], default: 'manual' },
  groupBy: { type: String, enum: ['none','priority','label','assignee','dueDate'], default: 'none' },
  order: { type: Number, default: 0 },   // sidebar sort order
  createdAt: Date,
  updatedAt: Date
}
```

### Task

```js
{
  _id: ObjectId,
  title: String,                          // required
  description: String,                    // markdown / rich text (Tiptap JSON)
  project: { type: ObjectId, ref: 'Project' },
  creator: { type: ObjectId, ref: 'User' },
  assignee: { type: ObjectId, ref: 'User' },
  parent: { type: ObjectId, ref: 'Task', default: null },  // for subtasks
  subtasks: [{ type: ObjectId, ref: 'Task' }],
  labels: [{ type: ObjectId, ref: 'Label' }],
  priority: { type: String, enum: ['p1','p2','p3','p4'], default: 'p4' },
  status: { type: String, enum: ['todo','in_progress','done','archived'], default: 'todo' },
  dueDate: Date,
  dueTime: String,                        // '14:30'
  isAllDay: { type: Boolean, default: true },
  completedAt: Date,
  order: { type: Number, default: 0 },   // for manual drag-and-drop sorting
  sectionId: String,                     // board column / list section
  recurring: {
    isRecurring: { type: Boolean, default: false },
    rrule: String,                       // RRULE string e.g. 'FREQ=DAILY;INTERVAL=1'
    nextDue: Date,
    originalTaskId: ObjectId            // points to the template task
  },
  reminder: {
    enabled: { type: Boolean, default: false },
    minutesBefore: { type: Number, default: 30 },
    absoluteTime: Date,                 // or an absolute datetime
    jobId: String                       // Bull job ID for cancellation
  },
  timeEstimate: Number,                  // minutes
  timeSpent: Number,                     // minutes (from Pomodoro sessions)
  attachments: [{
    name: String,
    url: String,                        // Cloudinary URL
    type: String,                       // MIME type
    size: Number,                       // bytes
    uploadedAt: Date
  }],
  checklist: [{
    _id: ObjectId,
    text: String,
    isChecked: { type: Boolean, default: false },
    order: Number
  }],
  comments: [{ type: ObjectId, ref: 'Comment' }],
  eisenhowerQuadrant: {                  // overrideable, auto-computed from priority + dueDate
    type: String,
    enum: ['do','schedule','delegate','eliminate'],
    default: null
  },
  isDeleted: { type: Boolean, default: false },  // soft delete
  deletedAt: Date,
  syncId: String,                        // client-side UUID for offline sync
  createdAt: Date,
  updatedAt: Date
}

// Indexes
Task.index({ project: 1, status: 1 })
Task.index({ creator: 1, dueDate: 1 })
Task.index({ assignee: 1, status: 1 })
Task.index({ 'recurring.nextDue': 1 })
Task.index({ syncId: 1 })
Task.index({ title: 'text', description: 'text' })  // full-text search
```

### Label

```js
{
  _id: ObjectId,
  name: String,
  color: String,                         // hex
  owner: { type: ObjectId, ref: 'User' },
  project: { type: ObjectId, ref: 'Project', default: null }, // null = global
  createdAt: Date
}
```

### Habit

```js
{
  _id: ObjectId,
  user: { type: ObjectId, ref: 'User' },
  name: String,                          // required
  description: String,
  icon: String,                          // emoji
  color: String,                         // hex
  frequency: {
    type: { type: String, enum: ['daily','weekly','custom'], default: 'daily' },
    daysOfWeek: [Number],               // [1,2,3,4,5] for weekdays
    timesPerWeek: Number                // e.g. 3 times per week
  },
  targetTime: String,                    // '08:00' preferred time
  reminderEnabled: { type: Boolean, default: false },
  reminderTime: String,                  // '07:45'
  currentStreak: { type: Number, default: 0 },
  longestStreak: { type: Number, default: 0 },
  totalCompletions: { type: Number, default: 0 },
  isArchived: { type: Boolean, default: false },
  order: Number,
  createdAt: Date,
  updatedAt: Date
}
```

### HabitLog

```js
{
  _id: ObjectId,
  habit: { type: ObjectId, ref: 'Habit' },
  user: { type: ObjectId, ref: 'User' },
  date: Date,                            // date only (no time), UTC midnight
  completed: { type: Boolean, default: false },
  note: String,                          // optional journal note
  completedAt: Date
}

HabitLog.index({ habit: 1, date: 1 }, { unique: true })
HabitLog.index({ user: 1, date: 1 })
```

### PomodoroSession

```js
{
  _id: ObjectId,
  user: { type: ObjectId, ref: 'User' },
  task: { type: ObjectId, ref: 'Task', default: null },
  type: { type: String, enum: ['work','short_break','long_break'] },
  duration: Number,                      // minutes
  startedAt: Date,
  completedAt: Date,
  wasCompleted: { type: Boolean, default: true },
  interruptions: { type: Number, default: 0 }
}

PomodoroSession.index({ user: 1, startedAt: -1 })
PomodoroSession.index({ task: 1 })
```

### Comment

```js
{
  _id: ObjectId,
  task: { type: ObjectId, ref: 'Task' },
  author: { type: ObjectId, ref: 'User' },
  content: String,                       // markdown
  mentions: [{ type: ObjectId, ref: 'User' }],
  isEdited: { type: Boolean, default: false },
  editedAt: Date,
  isDeleted: { type: Boolean, default: false },
  createdAt: Date,
  updatedAt: Date
}
```

### Notification

```js
{
  _id: ObjectId,
  user: { type: ObjectId, ref: 'User' },
  type: {
    type: String,
    enum: [
      'task_due_soon', 'task_overdue', 'task_assigned',
      'comment_mention', 'project_invite', 'habit_reminder',
      'ai_plan_ready', 'weekly_digest'
    ]
  },
  title: String,
  body: String,
  data: Object,                          // e.g. { taskId, projectId }
  isRead: { type: Boolean, default: false },
  readAt: Date,
  createdAt: Date
}

Notification.index({ user: 1, isRead: 1, createdAt: -1 })
```

### Integration

```js
{
  _id: ObjectId,
  user: { type: ObjectId, ref: 'User' },
  provider: { type: String, enum: ['github','slack','google_calendar','zapier'] },
  accessToken: String,                   // encrypted at rest
  refreshToken: String,
  expiresAt: Date,
  metadata: Object,                     // provider-specific (repo list, channel id, etc.)
  isActive: { type: Boolean, default: true },
  connectedAt: Date,
  updatedAt: Date
}
```

### RefreshToken

```js
{
  _id: ObjectId,
  user: { type: ObjectId, ref: 'User' },
  token: String,
  expiresAt: Date,
  createdAt: Date
}
```

---

## 6. API Routes

All routes prefixed with `/api`. Protected routes require `Authorization: Bearer <accessToken>` header.

### Auth — `/api/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/register` | Public | Register new user, send verify email |
| POST | `/login` | Public | Login, return access + set refresh cookie |
| POST | `/logout` | Protected | Invalidate refresh token |
| POST | `/refresh` | Public | Use refresh cookie to get new access token |
| GET | `/me` | Protected | Get current user profile |
| PATCH | `/me` | Protected | Update profile (name, avatar, timezone, settings) |
| POST | `/verify-email/:token` | Public | Verify email address |
| POST | `/forgot-password` | Public | Send password reset email |
| POST | `/reset-password/:token` | Public | Reset password |
| PATCH | `/change-password` | Protected | Change password (requires current password) |
| POST | `/push-subscribe` | Protected | Save web push subscription |
| DELETE | `/push-unsubscribe` | Protected | Remove push subscription |

### Tasks — `/api/tasks`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | Get all tasks (filter: project, status, label, priority, dueDate, assignee) |
| POST | `/` | Protected | Create task (supports NLP raw string) |
| GET | `/today` | Protected | Tasks due today + overdue |
| GET | `/upcoming` | Protected | Tasks due in next 7 days |
| GET | `/inbox` | Protected | Tasks with no project |
| GET | `/:id` | Protected | Get single task with subtasks, comments |
| PATCH | `/:id` | Protected | Update task fields |
| DELETE | `/:id` | Protected | Soft delete task |
| POST | `/:id/complete` | Protected | Mark task complete, handle recurring |
| POST | `/:id/uncomplete` | Protected | Mark task incomplete |
| PATCH | `/:id/reorder` | Protected | Update task order (drag and drop) |
| POST | `/:id/subtasks` | Protected | Add subtask |
| POST | `/:id/comments` | Protected | Add comment |
| GET | `/:id/comments` | Protected | Get comments |
| POST | `/:id/attachments` | Protected | Upload attachment |
| DELETE | `/:id/attachments/:attId` | Protected | Remove attachment |
| POST | `/bulk` | Protected | Bulk create (offline sync) |
| PATCH | `/bulk` | Protected | Bulk update |
| DELETE | `/bulk` | Protected | Bulk delete |
| POST | `/sync` | Protected | Offline delta sync — send queue, get changes |

### Projects — `/api/projects`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | Get user's projects |
| POST | `/` | Protected | Create project |
| GET | `/:id` | Protected | Get project with member list |
| PATCH | `/:id` | Protected | Update project (owner/admin only) |
| DELETE | `/:id` | Protected | Archive project (owner only) |
| POST | `/:id/invite` | Protected | Invite member by email |
| PATCH | `/:id/members/:userId` | Protected | Update member role |
| DELETE | `/:id/members/:userId` | Protected | Remove member |
| PATCH | `/:id/reorder` | Protected | Update sidebar order |

### Labels — `/api/labels`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | Get all user labels |
| POST | `/` | Protected | Create label |
| PATCH | `/:id` | Protected | Update label |
| DELETE | `/:id` | Protected | Delete label |

### Habits — `/api/habits`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | Get all habits |
| POST | `/` | Protected | Create habit |
| GET | `/:id` | Protected | Get habit with 90-day log |
| PATCH | `/:id` | Protected | Update habit |
| DELETE | `/:id` | Protected | Archive habit |
| POST | `/:id/log` | Protected | Mark habit done/undone for a date |
| GET | `/:id/stats` | Protected | Streak, completion rate, calendar data |

### Pomodoro — `/api/pomodoro`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/sessions` | Protected | Start / end a session |
| GET | `/sessions` | Protected | Get sessions (filter by date, task) |
| GET | `/stats` | Protected | Total focus time, sessions today/week |

### AI — `/api/ai`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/parse` | Protected | Parse NLP task string → structured task object |
| POST | `/daily-plan` | Protected | Generate today's prioritized task plan |
| POST | `/reschedule` | Protected | Suggest new dates for overdue tasks |
| POST | `/summarize-week` | Protected | Weekly productivity summary |
| POST | `/suggest-subtasks` | Protected | Suggest subtasks for a given task title |
| POST | `/chat` | Protected | Chat with AI about your tasks (streaming SSE) |

### Search — `/api/search`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/?q=` | Protected | Full-text search across tasks, projects, comments |

### Stats — `/api/stats`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/overview` | Protected | Tasks completed today / this week / this month |
| GET | `/focus` | Protected | Total focus time breakdown |
| GET | `/habits` | Protected | Habit completion rate over time |
| GET | `/productivity` | Protected | Best day of week, average completion rate |

### Notifications — `/api/notifications`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | Get notifications (paginated) |
| PATCH | `/:id/read` | Protected | Mark one as read |
| PATCH | `/read-all` | Protected | Mark all as read |
| DELETE | `/:id` | Protected | Delete notification |

### Integrations — `/api/integrations`

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Protected | List connected integrations |
| GET | `/github/connect` | Protected | OAuth redirect to GitHub |
| GET | `/github/callback` | Public | GitHub OAuth callback |
| GET | `/slack/connect` | Protected | OAuth redirect to Slack |
| GET | `/slack/callback` | Public | Slack OAuth callback |
| GET | `/google/connect` | Protected | OAuth redirect to Google Calendar |
| GET | `/google/callback` | Public | Google Calendar OAuth callback |
| DELETE | `/:provider` | Protected | Disconnect integration |
| POST | `/github/sync` | Protected | Sync GitHub issues to tasks |
| POST | `/google/sync` | Protected | Sync Google Calendar events |

### Webhooks — `/api/webhooks`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/zapier` | API key | Zapier trigger endpoint |
| POST | `/github` | GitHub secret | Receive GitHub issue events |

---

## 7. Feature Specifications

### 7.1 Natural Language Input

The quick-add bar appears at the top of every page. User types in plain English; the NLP parser extracts structured fields.

**Supported patterns:**

```
"Buy groceries tomorrow at 5pm #personal P2"
  → title: "Buy groceries"
  → dueDate: tomorrow's date
  → dueTime: "17:00"
  → label: "personal"
  → priority: "p2"

"Call client every monday at 10am !!"
  → title: "Call client"
  → recurring: FREQ=WEEKLY;BYDAY=MO
  → dueTime: "10:00"
  → priority: "p2" (!!=p2, !!!=p1)

"Fix bug in auth /work due next friday"
  → title: "Fix bug in auth"
  → project: work (fuzzy match)
  → dueDate: next Friday
```

**Parser rules:**
- Dates: parsed with chrono-node (supports "tomorrow", "next friday", "in 3 days", "jan 15")
- Priority: `P1`/`P2`/`P3`/`P4` or `!!!`/`!!`/`!`/no mark
- Labels: `#labelname`
- Project: `/projectname`
- Assignee: `@username`
- Recurrence: "every day", "every monday", "weekly", "monthly"

**UI behaviour:**
- As user types, a preview chip row shows parsed fields in real time
- Press Enter to create. Press Tab to edit a specific parsed field.
- If no date is parsed, task goes to Inbox with no due date.
- Backend `/api/ai/parse` is called as a fallback for ambiguous inputs.

### 7.2 Task Views

#### List view
- Tasks grouped by section (default: no grouping)
- Each row shows: checkbox, title, priority dot, labels, due date, assignee avatar
- Clicking a row opens the Task Detail drawer (right panel, doesn't navigate away)
- Inline editing: click title to edit directly in place
- Drag handles on left to reorder tasks
- Add task inline at bottom of each section
- Sections are collapsible with task count shown

#### Kanban board view
- Columns are sections (todo / in progress / done by default, or custom)
- Add column button
- Drag cards between columns (updates `status` or `sectionId`)
- Card shows: title, priority dot, due date, labels, assignee, subtask count, attachment count
- Click card to open Task Detail drawer

#### Table view (Notion-inspired)
- Spreadsheet-like grid
- Columns: Title, Status, Priority, Labels, Due Date, Assignee, Time Estimate, Created At
- Column visibility toggleable
- Sort by any column
- Inline cell editing
- Bulk select rows with checkbox

#### Calendar view
- Month and week toggles
- Tasks appear on their due date
- Drag task to a different date to update `dueDate`
- Colour-coded by priority
- Click task to open Task Detail drawer
- Tasks with no due date shown in a sidebar panel

#### Eisenhower matrix view
- 2×2 grid: Urgent+Important (Do), Not Urgent+Important (Schedule), Urgent+Not Important (Delegate), Neither (Eliminate)
- Auto-populated based on priority (P1/P2 = important) and due date (today/tomorrow = urgent)
- User can drag tasks between quadrants — updates `eisenhowerQuadrant` override

### 7.3 Task Detail Drawer

Opens as a right-side panel (no navigation change).

**Sections:**
- Title (editable inline)
- Description (Tiptap rich text editor — supports markdown, bullets, code blocks)
- Checklist (sub-items with progress bar)
- Subtasks (linked task list, expandable)
- Labels (multi-select)
- Priority (P1–P4 picker)
- Due date + time
- Recurring settings
- Assignee (project members only)
- Time estimate input
- Pomodoro — "Start focus session on this task" button + session history
- Attachments (upload + list)
- Comments (threaded, with @mention support)
- Activity log (created, updated, completed — last 20 events)
- Keyboard shortcut: `E` to open detail for selected task

### 7.4 Recurring Tasks

- RRULE-based (daily, weekly, monthly, yearly, custom)
- UI: "Repeat" picker with presets + custom rule builder
- On completion: the completed instance stays, a new instance is automatically created with `nextDue` date
- The `recurring.originalTaskId` links all instances to the template
- Editing a recurring task: prompt "Edit this task only / all future / all tasks"
- Cancelling recurrence: "Stop after this task / cancel all future"

### 7.5 Pomodoro Timer

- Persistent across navigation (timer runs in background via Zustand + Web Worker)
- States: idle → work → break → long break
- Timer visible in Header as a mini badge when running
- Full timer UI on the `/focus` route or as a floating widget
- On timer complete: browser notification fires even if tab is in background
- Each completed work session:
  - Creates a `PomodoroSession` document
  - Increments `task.timeSpent` for the linked task
  - Plays sound from user's selected sound pack
- Interrupt button: records session as incomplete, saves partial time
- Session summary shown after each pomodoro set

**Settings (per user):**
- Work duration (default 25 min)
- Short break (default 5 min)
- Long break (default 15 min)
- Long break after N sessions (default 4)
- Auto-start breaks (toggle)
- Auto-start next pomodoro (toggle)
- Sound: Bell / Digital / Soft / None

### 7.6 Habit Tracker

- Habits listed on `/habits` page
- Each habit shows: name, icon, today's completion button, current streak, weekly progress dots
- Completion graph: GitHub-style contribution heatmap (last 12 weeks)
- Clicking a day in the graph shows the note for that day
- Habit completion triggers a subtle confetti animation
- Streak rules:
  - Daily habit: complete once per calendar day to maintain streak
  - Weekly habit: complete N times per week (resets every Monday)
  - Missed day: streak resets to 0 (with a 1-day grace period toggle)
- Habit reorder via drag-and-drop

### 7.7 Weekly Planner

- Route: `/planner`
- Left panel: unscheduled tasks for the week (sorted by priority)
- Right panel: 7-day time-block calendar (15-min slots)
- Drag an unscheduled task onto a time slot → sets `dueDate` + `dueTime`
- Drag a time block to move it → updates task time
- Resize a block to change `timeEstimate`
- Colour coded by project
- Top of page: AI "Plan my week" button — AI fills in time blocks based on priorities and available time

### 7.8 Smart Lists

Auto-generated virtual lists, always up-to-date:

| Name | Filter logic |
|---|---|
| Inbox | No project assigned |
| Today | dueDate = today OR overdue |
| Upcoming | dueDate in next 7 days |
| Priority | P1 tasks across all projects |
| No date | Tasks with no dueDate |
| Assigned to me | assignee = current user |
| Completed | status = done (last 30 days) |

### 7.9 Filters & Saved Views

- Filter panel: project, label, priority, assignee, due date range, status, has attachment, recurring
- Filters can be combined (AND logic)
- Save a filter set as a named custom view that appears in sidebar
- Shared custom views per project (team members see the same saved view)

### 7.10 Global Search

- Keyboard shortcut: `Cmd/Ctrl + K`
- Searches: task titles, descriptions, comments, project names, label names
- MongoDB full-text index on `title` + `description`
- Results grouped by type
- Recent searches saved locally
- Filter results by project, status, date range

### 7.11 Collaboration

- Invite members to a project by email
- Roles:
  - **Owner** — full control, delete project
  - **Admin** — manage members, edit project settings
  - **Member** — create/edit/complete tasks
  - **Viewer** — read-only
- Task assignment: assign to any project member
- @mention in comments: triggers in-app + push notification for the mentioned user
- Real-time task updates via Socket.io (task updated by one member appears instantly for all)
- Activity log per task (who did what, when)

### 7.12 AI Features

All AI calls go through `/api/ai` and use `claude-sonnet-4-6`.

#### NLP parsing
- Called when natural language parser is uncertain
- Input: raw task string
- Output: `{ title, dueDate, dueTime, priority, labels, recurring, project }`

#### Daily plan
- Triggered at user's configured `dailyPlanningTime` via Bull job
- Input: all of user's incomplete tasks + their priorities + due dates + today's time blocks
- Output: ordered list of 5–8 recommended tasks for today, with reasoning
- Delivered as: push notification, in-app banner on Today page, optional email

#### Suggest subtasks
- On task creation/edit, "Suggest subtasks" button
- Input: task title + description
- Output: 3–6 suggested subtask titles
- User can accept all, cherry-pick, or dismiss

#### Reschedule overdue tasks
- "Reschedule overdue" button in Today view
- Input: all overdue tasks
- Output: suggested new dates for each, with reasoning
- User approves per-task before any changes apply

#### Weekly summary
- Sent every Sunday at configurable time
- Input: completed tasks, focus time, habit data for the week
- Output: narrative summary + next week suggestions
- Delivered as email + in-app notification

#### AI chat
- Drawer accessible from `?` button in header
- Streaming SSE response (typewriter effect)
- Context: all of user's tasks, projects, today's plan
- Example prompts built-in: "What should I work on first?", "Which tasks are blocking me?", "Summarise my week"

### 7.13 Notifications & Reminders

**In-app notifications:**
- Bell icon in header with unread count badge
- Dropdown list — click to navigate to the related task/project
- Mark all read button

**Push notifications (Web Push):**
- Permission requested after user completes first task (not on first load)
- Fires via Bull job for: task due soon, habit reminder, AI daily plan ready, @mention

**Email notifications:**
- Task due soon (if push not available)
- Project invite
- Weekly summary
- All email notifications have one-click unsubscribe

**Reminder settings per task:**
- N minutes before due (15, 30, 60, 120, 1440)
- Or a specific absolute date+time
- Bull job created on task save, cancelled/rescheduled on due date change

---

## 8. Frontend Architecture

### Routing structure

```
/                   → redirect to /today
/login
/register
/verify-email/:token
/reset-password/:token
/today              → Today smart list
/inbox              → Inbox
/upcoming           → Upcoming
/search             → Global search
/planner            → Weekly planner
/habits             → Habit tracker
/stats              → Productivity dashboard
/settings           → User settings (tabs: profile, notifications, integrations, billing)
/p/:projectId       → Project page (list/board/table/calendar view switcher)
/t/:taskId          → Task detail (deeplink — opens AppShell with drawer open)
```

### React Query conventions

- All server state fetched and cached via React Query
- Query keys follow pattern: `['tasks', { projectId, status, ... }]`
- Optimistic updates for task complete, reorder, and field edits
- On mutation error: rollback + show toast "Changes couldn't be saved"
- Stale time: 30s for tasks, 5 minutes for projects/labels
- Background refetch on window focus: enabled

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Q` | Open quick-add task input |
| `Cmd/Ctrl+K` | Open search |
| `E` | Open detail drawer for selected task |
| `Space` | Complete/uncomplete selected task |
| `1–4` | Set priority P1–P4 on selected task |
| `D` | Set due date on selected task |
| `P` | Open Pomodoro for selected task |
| `Esc` | Close drawer / modal |
| `?` | Open keyboard shortcut help modal |
| `G then T` | Navigate to Today |
| `G then I` | Navigate to Inbox |
| `G then U` | Navigate to Upcoming |

---

## 9. State Management

### Zustand stores

**`useAuthStore`**
```js
{ user, accessToken, setUser, setToken, logout }
```

**`useUIStore`**
```js
{
  sidebarOpen, setSidebarOpen,
  activeView,  setActiveView,   // 'list' | 'board' | 'table' | 'calendar' | 'matrix'
  taskDrawerOpen, openTaskDrawer, closeTaskDrawer,
  activeTaskId, setActiveTaskId,
  theme, setTheme,
  commandPaletteOpen, setCommandPaletteOpen
}
```

**`usePomodoroStore`**
```js
{
  isRunning, phase, sessionCount,
  timeRemaining, linkedTaskId,
  start, pause, resume, skip, reset,
  settings
}
```

**`useOfflineStore`**
```js
{
  isOnline,
  pendingQueue: [],             // array of { operation, payload, syncId, timestamp }
  addToQueue, removeFromQueue,
  syncAll                       // called on reconnect
}
```

---

## 10. Authentication & Authorization

- Access token: JWT, 15-minute expiry, sent in `Authorization` header
- Refresh token: JWT, 7-day expiry, stored in `httpOnly` `Secure` `SameSite=Strict` cookie + `RefreshToken` collection
- On 401: Axios interceptor silently calls `/auth/refresh`, retries original request
- On refresh failure: redirect to `/login`
- Passwords: bcrypt, salt rounds = 12
- Email verification: 24-hour token sent on register
- Password reset: 10-minute token sent by email
- Google OAuth: optional, linked to existing account by email match

**Project role enforcement:**
- `role.middleware.js` reads `project.members[].role` for the requesting user
- Viewer cannot POST/PATCH/DELETE tasks or comments
- Member cannot change project settings or manage members
- Admin cannot delete the project
- Owner has full access

---

## 11. Offline Support

**Strategy:** Offline-first with IndexedDB queue + delta sync.

**How it works:**
1. On every mutating API call, `useOfflineStore` checks `navigator.onLine`.
2. If offline: write to IndexedDB queue with a `syncId` UUID + timestamp + operation type + payload. Show UI immediately (optimistic).
3. On reconnect (`online` event): call `/api/tasks/sync` with the queued operations.
4. Server applies operations in timestamp order, returns any server-side changes made by other users/devices since last sync.
5. Client merges: last-write-wins for field updates, soft-delete wins for deletions.
6. Successful queued items removed from IndexedDB.

**What works offline:**
- View all tasks (cached by React Query)
- Create, edit, complete, delete tasks
- Create subtasks, checklist items
- Mark habits complete
- View projects and labels

**What requires connection:**
- AI features
- File uploads
- Push notifications
- Collaboration real-time updates
- Search (falls back to in-memory filter of cached tasks)

---

## 12. Real-time & WebSockets

Using Socket.io on the server, `socket.io-client` on the frontend.

**Connection:** established on login, disconnected on logout.

**Rooms:**
- Each user joins room `user:{userId}`
- Each project member joins room `project:{projectId}`

**Events emitted by server:**

| Event | Room | Payload |
|---|---|---|
| `task:created` | project | full task object |
| `task:updated` | project | `{ taskId, changes }` |
| `task:deleted` | project | `{ taskId }` |
| `task:completed` | project | `{ taskId, completedAt }` |
| `comment:added` | project | full comment object |
| `notification:new` | user | notification object |
| `project:member_joined` | project | user summary |
| `habit:updated` | user | habit + today's log |

**Client handling:**
- On receiving `task:updated` for a task the user has open in the drawer → show a "This task was updated" banner with "Refresh" button (don't overwrite unsaved changes)
- On receiving `notification:new` → increment bell badge + show a toast

---

## 13. AI Integration

**Model:** `claude-sonnet-4-6` via Anthropic API.

**System prompt (base — injected on every AI call):**

```
You are FlowTask's AI assistant. You help users manage tasks, plan their day, and stay productive.
You always respond in valid JSON when a structured response is requested.
You are concise, practical, and positive without being annoying.
Today's date is {date}. The user's timezone is {timezone}.
```

**NLP parse prompt:**
```
Parse this task string into structured JSON.
Input: "{rawInput}"
Return ONLY valid JSON: { title, dueDate (ISO), dueTime (HH:mm|null), priority (p1-p4), labels (string[]), projectHint (string|null), recurring (rrule string|null) }
```

**Daily plan prompt:**
```
Here are the user's incomplete tasks: {tasksJSON}
Today is {date}. The user has approximately {availableHours} hours available.
Select and order 5-8 tasks they should focus on today. Return JSON array: [{ taskId, reason }]
```

**Chat context injection:**
```
User has {totalTasks} incomplete tasks. Today's tasks: {todayTasksJSON}.
Recent completions: {recentJSON}. Habit streak data: {habitsJSON}.
```

**Streaming for chat:**
- Server uses Anthropic streaming API
- Sends `text/event-stream` SSE to client
- Client renders tokens as they arrive (typewriter effect)
- On stream end, full response saved to conversation history (in-memory per session, not persisted)

---

## 14. Notifications & Reminders

**Reminder scheduling flow:**
1. User saves a task with `reminder.enabled = true`
2. `reminder.service.js` calculates fire time = `dueDate - minutesBefore`
3. Creates a Bull delayed job with `jobId` = `reminder:{taskId}`
4. On task update (due date change): cancel old job, create new one
5. On task delete/complete: cancel the job
6. Job fires → creates `Notification` doc → sends Web Push (if subscription exists) → sends email (if push not available)

**Habit reminders:**
- Daily cron job at midnight creates Bull jobs for each habit with `reminderEnabled = true`
- Fires at user's configured `reminderTime`

**AI daily plan:**
- Cron job checks all users' `dailyPlanningTime`
- Fires AI plan generation job per user
- Result stored as notification + cached in Redis for 24 hours

---

## 15. Integrations

### GitHub
- OAuth 2.0 flow
- After connect: user selects which repos to watch
- Sync: GitHub issues → FlowTask tasks (one-way or two-way toggle)
- Field mapping: issue title → task title, issue body → description, milestone → due date, label → label
- Webhook: on issue close → complete task; on task complete → close issue (if two-way)

### Slack
- OAuth 2.0
- After connect: user picks a Slack channel
- Slash command `/flowtask add Buy milk tomorrow` → creates task
- Notifications: due soon and overdue tasks posted to channel (daily digest)

### Google Calendar
- OAuth 2.0
- Two-way sync: tasks with due date appear as calendar events; GCal events can be imported as tasks
- Sync runs every 15 minutes via Bull job

### Zapier
- Outbound webhook: on task created / completed / deleted
- Inbound: POST to `/api/webhooks/zapier` with API key creates a task
- API key generated in Settings → Integrations

---

## 16. UI & Design System

### Colour tokens

```css
--color-p1: #ef4444;    /* red — urgent */
--color-p2: #f97316;    /* orange — high */
--color-p3: #3b82f6;    /* blue — medium */
--color-p4: #6b7280;    /* grey — low/no priority */

--color-brand: #7c3aed;       /* violet */
--color-brand-light: #ede9fe;
```

### Typography

- Font: Inter (loaded via Google Fonts)
- Scale: 12px / 13px / 14px / 16px / 20px / 24px
- Task titles: 14px regular
- Section headers: 12px medium uppercase + letter-spacing

### Spacing

- Base unit: 4px
- Common: 8px, 12px, 16px, 24px, 32px

### Components (all in `src/components/ui/`)

- **Button** — variants: primary, secondary, ghost, danger; sizes: sm, md, lg; loading state
- **Input** — with label, error, helper text, left/right icon slots
- **Modal** — backdrop blur, ESC to close, focus trap, `Portal` rendered
- **Badge** — priority colours, label colours, status colours
- **Tooltip** — appears on hover after 300ms delay, keyboard accessible
- **Dropdown** — keyboard navigable, closes on outside click
- **Avatar** — initials fallback, size variants
- **Skeleton** — used in all loading states (no spinner)
- **Toast** — success / error / info; auto-dismiss after 4s; max 3 visible

### Responsive breakpoints

- Mobile: < 640px — single column, no sidebar (bottom nav), no drawer (full page)
- Tablet: 640–1024px — sidebar collapses to icon-only
- Desktop: > 1024px — full sidebar + task detail drawer side-by-side

### Dark mode

- Follows system preference by default
- User can override in Settings
- Tailwind `dark:` classes throughout, `class="dark"` applied to `<html>`

### Animations

- Task complete: checkbox checkmark draws, title gets strikethrough
- Drag preview: card lifts with subtle scale (1.02)
- Drawer: slides in from right (200ms ease-out)
- Toast: slides in from top-right
- Habit complete: confetti burst (canvas-confetti, 1s)
- Page transitions: fade (100ms)
- No animation for users with `prefers-reduced-motion`

---

## 17. Progressive Disclosure

Users are shown features gradually based on `user.onboardingStep`:

| Step | Unlocked when | New feature revealed |
|---|---|---|
| 0 | Account created | List view only, quick-add bar |
| 1 | First task completed | Priority picker + due dates |
| 2 | 5 tasks created | Labels + Projects |
| 3 | 3 tasks completed | Board view + Today/Upcoming smart lists |
| 4 | 7-day usage | Pomodoro timer + Habits |
| 5 | 14-day usage | AI features + Integrations + Planner |

- Each step shows a subtle "New feature unlocked" tooltip, not a modal
- User can force-unlock all features in Settings → "Power user mode"

---

## 18. Error Handling

### Backend

- All async route handlers wrapped in `catchAsync(fn)` — no try/catch needed
- `AppError` class: `new AppError('message', statusCode)`
- Global `error.middleware.js` handles all uncaught errors:
  - Mongoose validation error → 400
  - Mongoose duplicate key → 409
  - JWT errors → 401
  - `AppError` → uses its statusCode
  - Everything else in production → 500 with generic message (full error logged)
- All responses follow: `{ success: true/false, data: {}, message: '', error: '' }`

### Frontend

- Axios interceptor: catches 401 → refresh flow; logs other errors
- React Query `onError`: shows toast with error message
- Error Boundary wraps each page — shows fallback UI, logs to console
- Offline-aware: API errors when offline are silently queued, not shown as errors

---

## 19. Performance

- **React Query caching:** prevents redundant API calls
- **Virtualized lists:** `@tanstack/react-virtual` for task lists > 50 items
- **Code splitting:** each page lazy-loaded (`React.lazy`)
- **Image optimisation:** Cloudinary `auto` format + `q_auto` on all avatars and attachments
- **Debounce:** NLP input parser debounced 300ms; search input debounced 400ms
- **Web Worker:** Pomodoro timer runs in a Web Worker so it's unaffected by tab throttling
- **Service Worker:** Workbox caches static assets + API GET responses for offline
- **MongoDB indexes:** defined in schema section — ensure all are applied on startup
- **Redis caching:** AI daily plan cached per user for 24 hours

---

## 20. Testing

### Backend

- **Framework:** Jest + Supertest
- **Database:** MongoDB Memory Server (in-memory MongoDB for tests)
- **Coverage target:** 80% on controllers and services
- Files: `server/src/**/*.test.js`
- Key test suites: auth flow, task CRUD, recurring task logic, NLP parser, reminder scheduling

### Frontend

- **Framework:** Vitest + React Testing Library
- **Coverage target:** 70% on components and hooks
- Files: `client/src/**/*.test.jsx`
- Key test suites: TaskInput NLP preview, task completion optimistic update, offline queue, Pomodoro timer state machine

### E2E

- **Framework:** Playwright
- Key flows: register → create task → complete task → check stats; Pomodoro session; Habit streak

---

## 21. Deployment

### Backend (Railway)
- Dockerfile at `server/Dockerfile`
- Environment variables set in Railway dashboard
- Redis addon from Railway marketplace
- Auto-deploy on push to `main`
- Health check endpoint: `GET /api/health`

### Frontend (Vercel)
- `vite build` output from `client/dist`
- Environment variables set in Vercel dashboard
- Auto-deploy on push to `main`
- Preview deployments on all PRs

### MongoDB
- MongoDB Atlas (M0 free tier for dev, M10 for prod)
- IP whitelist: Railway static IP

### GitHub Actions CI (`ci.yml`)
```yaml
- Lint (ESLint)
- Type check (if TypeScript added later)
- Run backend tests
- Run frontend tests
- Build frontend
- Deploy to Railway + Vercel (on main only)
```

---

## 22. Phase-wise Build Plan

### Phase 1 — Core (Weeks 1–3)

**Goal:** A working, shippable task manager.

- [ ] Project setup: monorepo, Vite, Express, MongoDB, Tailwind
- [ ] Auth: register, login, logout, JWT refresh, email verify
- [ ] User model + settings
- [ ] Task CRUD (title, priority, due date, status)
- [ ] Project CRUD + Inbox auto-project
- [ ] Labels CRUD
- [ ] List view with inline add, complete, delete
- [ ] Task Detail drawer (title, description, priority, due date, labels)
- [ ] Today + Upcoming smart lists
- [ ] Natural language input (client-side parser)
- [ ] Sidebar navigation
- [ ] Basic responsive layout
- [ ] Offline-first with IndexedDB queue
- [ ] Toast notifications
- [ ] Basic keyboard shortcuts (Q, Esc, Space)

### Phase 2 — Views & Power Features (Weeks 4–6)

**Goal:** Multi-view power with Pomodoro and habits.

- [ ] Kanban board view with drag-and-drop sections
- [ ] Table view
- [ ] Calendar view
- [ ] Eisenhower matrix view
- [ ] View switcher per project
- [ ] Subtasks
- [ ] Checklist inside tasks
- [ ] File attachments (Cloudinary)
- [ ] Recurring tasks (RRULE)
- [ ] Task reminders (Bull + push notifications)
- [ ] Pomodoro timer (Web Worker + session tracking)
- [ ] Habit tracker + HabitLog + streak calculation
- [ ] Habit completion heatmap
- [ ] Weekly Planner page
- [ ] Global search (full-text MongoDB)
- [ ] Filters + saved views
- [ ] Dark mode

### Phase 3 — AI, Collaboration & Integrations (Weeks 7–9)

**Goal:** What makes FlowTask genuinely different.

- [ ] AI NLP fallback parser (Claude API)
- [ ] AI daily plan (morning notification + Today page banner)
- [ ] AI suggest subtasks
- [ ] AI reschedule overdue
- [ ] AI chat drawer (streaming SSE)
- [ ] Weekly AI summary email
- [ ] Real-time collaboration (Socket.io)
- [ ] Project member invite + roles
- [ ] Task assignment
- [ ] Comments + @mentions
- [ ] Activity log per task
- [ ] In-app notification centre
- [ ] Productivity stats dashboard (Recharts)
- [ ] GitHub integration
- [ ] Google Calendar sync
- [ ] Slack integration
- [ ] Zapier webhook
- [ ] Progressive disclosure onboarding flow
- [ ] PWA manifest + install prompt
- [ ] Performance: virtualised lists, code splitting

---

*Last updated: June 2026*  
*Maintained by: Vivek*
