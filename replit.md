# Aura Natural - Natural Skincare E-commerce Platform

## Overview

Aura Natural is a premium natural skincare e-commerce platform built with React and Express. The application showcases organic beauty products with an elegant, wellness-focused design inspired by brands like Aesop and Herbivore Botanicals. It features a customer registration system, subscription plans, and a skin quiz to help users find personalized product recommendations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side routing)
- **State Management**: TanStack React Query for server state
- **Forms**: React Hook Form with Zod validation
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Build Tool**: Vite

**Design System:**
- Custom color palette based on natural/organic theme (turquoise, purple, aqua, beige)
- Typography: Playfair Display (serif), Poppins (sans-serif), Dancing Script (accent)
- Component library: shadcn/ui (New York style variant)
- Animations: Intersection Observer-based scroll animations for progressive disclosure

**Key Pages:**
- Home: Multi-section landing page with hero, products, team, testimonials
- Subscriptions: Subscription plan comparison (feminine and premium tiers)
- Register: Customer registration form with full validation
- SkinQuiz: Interactive quiz for personalized product recommendations

**Component Architecture:**
- Presentational components organized by feature (About, Products, Team, etc.)
- Reusable UI components from shadcn/ui library
- Custom hooks for mobile detection and toast notifications

### Backend Architecture

**Technology Stack:**
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ES modules
- **ORM**: Drizzle ORM
- **Database**: PostgreSQL (via Neon serverless)
- **Session Storage**: connect-pg-simple for PostgreSQL-backed sessions

**API Design:**
- RESTful endpoints under `/api` prefix
- Zod schema validation for all incoming data
- Centralized error handling middleware
- Request/response logging for API endpoints

**Storage Layer:**
- Abstraction interface (`IStorage`) for data operations
- In-memory implementation (`MemStorage`) for development
- Database schema defined in shared/schema.ts for type safety across client/server

**Database Schema:**
- **users**: Authentication (username/password)
- **customers**: Customer profiles (name, email, phone, CPF, address details)
- **subscriptions**: Subscription plans (customer association, gender, plan type, status)
- **skinQuizResults**: Quiz responses and personalized recommendations

### Code Organization

**Monorepo Structure:**
- `/client`: Frontend application (React/Vite)
- `/server`: Backend application (Express)
- `/shared`: Shared TypeScript types and schemas (Drizzle + Zod)
- `/attached_assets`: Static assets (images, logos)

**Path Aliases:**
- `@/`: Client source directory
- `@shared/`: Shared schemas and types
- `@assets/`: Attached assets directory

**Development Workflow:**
- Development mode runs Vite dev server with HMR
- Production build creates bundled client and server artifacts
- TypeScript compilation checked separately from builds

### Validation & Type Safety

**Schema-First Approach:**
- Drizzle schema definitions serve as source of truth
- Zod schemas generated from Drizzle (`createInsertSchema`)
- Full type inference from database to API to frontend

**Form Validation:**
- Client-side validation using Zod + React Hook Form
- Server-side validation using same Zod schemas
- Type-safe error handling throughout

## External Dependencies

### Third-Party Services

**Database:**
- Neon Serverless PostgreSQL (`@neondatabase/serverless`)
- Connection via `DATABASE_URL` environment variable
- Drizzle ORM for database operations and migrations

**UI Component Library:**
- Radix UI primitives (headless accessible components)
- shadcn/ui built on top of Radix
- Lucide React for icons

**Development Tools:**
- Replit-specific plugins for development banner, error overlay, and cartographer (file navigation)
- Vite for fast development and optimized production builds

### Key NPM Packages

**Frontend:**
- `@tanstack/react-query`: Server state management
- `wouter`: Lightweight routing
- `react-hook-form`: Form state management
- `@hookform/resolvers`: Zod integration for forms
- `tailwindcss`: Utility-first CSS framework
- `class-variance-authority`: Type-safe variant styling
- `date-fns`: Date manipulation

**Backend:**
- `express`: Web server framework
- `drizzle-orm`: TypeScript ORM
- `drizzle-zod`: Generate Zod schemas from Drizzle
- `connect-pg-simple`: PostgreSQL session store
- `zod`: Runtime type validation

**Build Tools:**
- `vite`: Frontend build tool
- `esbuild`: Backend bundler
- `tsx`: TypeScript execution for development
- `drizzle-kit`: Database migrations

### Configuration Files

- `tailwind.config.ts`: Custom design tokens and theme
- `vite.config.ts`: Build configuration with path aliases
- `drizzle.config.ts`: Database connection and migration settings
- `tsconfig.json`: TypeScript compiler options with path mapping
- `components.json`: shadcn/ui configuration