# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, featuring AI-powered tools. It provides an executive dashboard, Google Calendar integration, a Notion-style workspace, billing capabilities, and biometric authentication. The platform is optimized for Replit deployment, aiming to deliver a robust and production-ready solution for businesses.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture

The application utilizes a modern tech stack, including React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter for the frontend, with PWA support. The backend is an Express.js and TypeScript API, integrated with PostgreSQL using Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and security middleware. The system features a unified multi-channel notification service (Push, Email, WhatsApp) with intelligent channel selection. UI/UX emphasizes a premium theme with glassmorphism, golden accents, and a customizable color scheme selector. The project structure is modular, separating frontend, backend, and shared code.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization and manual event creation with Google Meet integration.
- Notion-style Workspace with pages and databases.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.

**Technical Implementations:**
- Background job queues for async processing.
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Unified multi-channel notification system.
- Standardized desktop page headers.
- Customizable color scheme selector.

**UI/UX Design:**
- Premium theme with glassmorphism and golden accents.
- Customizable color scheme selector.
- Consistent desktop page headers.

**Feature Specifications:**
- Supports **MULTIPLE PLATFORMS** running concurrently:
    - Executive Dashboard (`/dashboard`)
    - Forms Platform (`/formulario`) - designed for integration
    - Billing System (`/faturamento`) - already integrated
- Navigation added for Forms Platform in both Desktop and Mobile menus.

## External Dependencies

- **Pluggy.ai:** Open Banking integration.
- **Supabase:** Workspace storage.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Recent Changes

### October 31, 2025 - Evolution API Integration - COMPLETED ✅
- ✅ Verified complete Evolution API integration (backend + frontend)
- ✅ Enhanced WhatsApp page with configuration navigation buttons
- ✅ Added MessageCircle and Settings icons for better UX
- ✅ Created comprehensive documentation (EVOLUTION_API_SETUP_COMPLETO.md - 628 lines)
- ✅ Verified all Evolution API routes working:
  - GET /api/evolution/qrcode - QR Code generation
  - GET /api/evolution/status - Connection status
  - POST /api/evolution/create - Instance creation
  - POST /api/evolution/logout - Disconnect
  - DELETE /api/evolution/delete - Delete instance
- ✅ Verified credentials management routes:
  - PUT /api/credentials/evolution_api - Save credentials
  - GET /api/credentials/evolution_api - Retrieve credentials
  - POST /api/credentials/test/evolution_api - Test connection
- ✅ Settings page has complete Evolution API configuration form with:
  - API URL input
  - API Key input (password type for security)
  - Instance name input
  - Save and Test Connection buttons
- ✅ WhatsApp page has navigation buttons to Settings when not configured

### October 31, 2025 - GitHub Import Setup - COMPLETED ✅
- ✅ Successfully imported project from GitHub to Replit environment
- ✅ Installed all dependencies (845 npm packages) using npm install
- ✅ Created missing shared/db-schema.ts file with complete table definitions
- ✅ Configured PostgreSQL database (DATABASE_URL auto-provided by Replit)
- ✅ Pushed database schema successfully using Drizzle ORM (all 30+ tables created)
- ✅ Configured workflow "Dev Server" to run on port 5000 with webview output
- ✅ Frontend properly configured with allowedHosts: true for Replit proxy (vite.config.ts)
- ✅ Backend integrated with Vite middleware on port 5000 (unified server in server/index.ts)
- ✅ Set up environment variables (JWT_SECRET, SESSION_SECRET, user credentials via start.sh)
- ✅ Configured VM deployment (npm run build + npm start)
- ✅ Application running successfully on port 5000 with mock data for optional integrations
- ✅ Verified server startup: database connected, routes registered, background jobs initialized

### Current Status
✅ **Application Running:** Development server active on port 5000 (verified - Oct 31, 2025)
✅ **Database:** PostgreSQL connected with schema pushed successfully (30+ tables)
✅ **Frontend:** React 18 + TypeScript + Vite with HMR working
✅ **Backend:** Express.js server integrated and running (unified with Vite on port 5000)
✅ **Build System:** Vite configured with host 0.0.0.0 and allowedHosts: true
✅ **Deployment:** VM deployment configured (build + npm start)
✅ **Background Jobs:** Queue system initialized (emails, analytics, notifications, data-processing)
⚠️ **Optional Integrations:** Running with mock data/disabled (Supabase, Redis, Sentry, Resend, Firebase)
  - These can be configured later via environment variables or web UI at /configuracoes

### Login Credentials
- Email: daviemericko@gmail.com
- Password: 123456

### Next Steps for Production
1. Configure optional integrations via environment variables:
   - REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY (for Workspace)
   - PLUGGY_CLIENT_ID and PLUGGY_CLIENT_SECRET (for Billing)
   - SENTRY_DSN (for error monitoring)
   - RESEND_API_KEY (for email)
   - Redis credentials (for caching)
2. Generate production JWT_SECRET and SESSION_SECRET
3. Deploy using the publish button (configured as VM deployment)