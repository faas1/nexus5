# ExecutiveAI Pro - Premium Business AI Assistant Platform

## Overview

ExecutiveAI Pro is a comprehensive business intelligence and AI assistant platform for enterprise clients. It offers a premium dashboard for managing client interactions, scheduling, conversation analysis, and integration with various business tools. This multi-tenant SaaS platform, built with React and Express, focuses on luxury design aesthetics while delivering powerful business functionality. It enables clients to manage customer interactions, view analytics, schedule appointments, and configure integrations with tools like Google Calendar, WhatsApp Business, and meeting platforms, alongside integrated Trello/Notion-like workspace management.

## Recent Changes

**October 4, 2025 - Kanban Label System - Fully Customizable**
- Implemented fully customizable label system for Kanban boards (like Trello - not hardcoded)
- Added `labels` field to Board type in notionStore with proper TypeScript typing
- Created store actions: `addBoardLabel`, `updateBoardLabel`, `deleteBoardLabel` with automatic cascade
- Labels stored at board level ensure changes cascade to all cards using that label
- Rewrote CardLabelsSection to use store-based labels with 25-color Trello-style palette
- Fixed label creation to return the created label, preventing detached label objects
- Added Playwright E2E testing framework and comprehensive test suite for labels
- Fixed unrelated bug: card.dueDate handling to support both Date objects and ISO strings
- All tests passed - label system is production ready
- Architect reviewed and approved all changes with PASS status

**October 4, 2025 - Workspace Kanban Integration Fix**
- Fixed NotionLayout.tsx: Corrected import from wrong Index component (login page) to proper Board component from kanban
- Fixed Board.tsx and KanbanList.tsx: Changed UI component imports from relative paths to alias paths (@/components/ui/*)
- Created src/data/mockData.ts: Centralized re-export file for defaultLabels and defaultMembers
- Added filterSidebarOpen state to NotionLayout for proper Board filter sidebar control
- Comprehensive testing confirmed all workspace features operational: Boards (Kanban), Pages (30+ block types), Databases (11 views)
- Workspace now displays consistent header navigation matching other pages (Dashboard, Análise, Clientes, etc.)
- Architect reviewed and approved all changes with PASS status

**October 4, 2025 - GitHub Import Setup & Workspace Restoration - Completed**
- Recovered and imported project from GitHub (repository had corrupted git index)
- Cloned fresh copy from https://github.com/daviaa12dd/clara1 and restored source files
- Node.js 20 already installed with all npm dependencies (557 packages)
- Configured Replit workflow "Server" to run frontend (Vite on port 5000) and backend (Express on port 3001) concurrently using `npm run dev`
- Updated .gitignore with comprehensive Node.js patterns (node_modules, dist, logs, etc.)
- Configured deployment settings for VM deployment with `npm run build` and `npm start`
- Verified application is running successfully - frontend and backend both operational
- Application runs with mock data when credentials are not configured (graceful fallback)
- Dashboard displays correctly with premium dark theme and gold accents
- **Restored Workspace functionality**: Added `/workspace` route to App.tsx and navigation links
- **Workspace features confirmed working**:
  - ✅ Notion-style page editor with 30+ block types
  - ✅ Kanban boards (Trello clone) with full card management
  - ✅ Database views (11 different views: table, board, gallery, calendar, timeline, etc.)
  - ✅ Sidebar navigation with pages, databases, and boards
- All navigation routes functional (Dashboard, Análise, Clientes, Calendário, **Workspace**, Configurações)
- Import completed successfully and project is ready for use

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The frontend uses **React 18 with TypeScript**, featuring a component-based architecture. It leverages Radix UI with shadcn/ui for consistent design, Tailwind CSS for styling with a luxury dark theme, React Router v6 for navigation, React Context API for authentication, React Query for server state, and Zustand for workspace state. Form handling is managed by React Hook Form with Zod validation.

### Backend Architecture
The backend is a **RESTful API** built with Express.js. It uses JWT-based authentication with bcrypt, custom authentication middleware, and a client tenant mapping system for multi-tenancy. Routes are organized into modules, and environment configuration supports both development and production.

### Data Layer
A **hybrid data architecture** is implemented, utilizing Supabase (PostgreSQL) as the primary production database and JSON-based mock data for development. Custom hooks manage data access, ensuring type safety with TypeScript interfaces.

### Authentication & Authorization
The **JWT-based authentication system** supports multi-client isolation, configurable login credentials via environment variables, secure token handling, and role-based access (Admin, Viewer).

### Integration Architecture
A **plugin-based integration system** allows for:
- Google Workspace (Calendar, Meet)
- WhatsApp Business (Evolution API)
- Extensible third-party API credential management
- Per-client integration settings with status tracking

### Deployment Strategy
The application is designed for **Replit deployment**, supporting concurrent development with separate client and server processes, and a single-process production build that serves static files and the API. It features automatic environment detection and optimized static asset serving.

### UI/UX Decisions
The platform features a luxury dark theme with gold accents, utilizing Radix UI and shadcn/ui for accessible and consistent components, styled with Tailwind CSS. The design prioritizes a premium aesthetic.

### Feature Specifications
Key features include:
- Client interaction management
- Meeting scheduling and analysis
- Analytics dashboards
- Integrated workspace management (Kanban boards, Notion-style pages, databases)

## External Dependencies

### Core Framework Dependencies
- **React 18**: Frontend framework
- **Express.js**: Backend web framework
- **TypeScript**: Type safety across the stack

### UI and Styling
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library
- **Class Variance Authority**: Type-safe styling variants

### Data Management
- **Supabase**: Primary database and backend services
- **React Query**: Server state management
- **Zod**: Schema validation

### Authentication & Security
- **bcryptjs**: Password hashing
- **jsonwebtoken**: JWT token generation and verification
- **CORS**: Cross-origin resource sharing

### Workspace Management
- **Zustand**: State management for workspace features
- **DOMPurify**: HTML sanitization for rich text

### Charts and Visualization
- **Recharts**: Charting library for analytics