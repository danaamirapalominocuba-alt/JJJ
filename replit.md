# Overview

FREELARTE is a retro-pixel art social networking platform designed specifically for Latin American artists. The application features a vibrant neon-pixel aesthetic with a black background and bright colors (magenta, cyan, green, yellow). It serves as a freelance marketplace where artists can showcase their work, connect with other creators, and find collaboration opportunities.

The platform supports multiple art techniques including digital art, traditional painting, drawing, pixel art, mixed media, and 3D art. Artists can create profiles, share their artwork, follow other artists, and communicate through a messaging system for potential commissions.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for development
- **Styling**: Tailwind CSS with custom pixel-art themed design system
- **Component Library**: Shadcn/UI components with Radix UI primitives
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation

## Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Language**: TypeScript with ES modules
- **Development**: Hot reloading with Vite middleware integration
- **Storage**: In-memory storage implementation with interface-based design for easy database migration
- **API**: RESTful endpoints for artists, posts, follows, and messages

## Data Storage Solutions
- **Current**: MemStorage class with in-memory data structures (Maps)
- **Database Ready**: Drizzle ORM configured for PostgreSQL migration
- **Schema**: Shared TypeScript schema definitions using Drizzle with Zod validation
- **Tables**: Artists, posts, follows, and messages with proper relationships

## Authentication and Authorization
- **Current Implementation**: Simplified with hardcoded user IDs for development
- **Session Management**: Connect-pg-simple configured for PostgreSQL session storage
- **Future Ready**: Infrastructure prepared for proper authentication system

## External Service Integrations
- **Database**: Neon Database (PostgreSQL) configured via environment variables
- **Image Hosting**: External URLs for artwork images (Unsplash, Pixabay for sample content)
- **Fonts**: Google Fonts integration (Orbitron, Architects Daughter, DM Sans, Fira Code)
- **Development**: Replit-specific plugins and banner integration

## Key Design Patterns
- **Separation of Concerns**: Clear separation between client, server, and shared code
- **Interface-Based Storage**: IStorage interface allows easy switching between storage implementations
- **Type Safety**: Full TypeScript coverage with shared schema types
- **Component Composition**: Reusable UI components with variant-based styling
- **Responsive Design**: Mobile-first approach with pixel-art aesthetic maintained across devices

## Development Workflow
- **Build Process**: Vite for frontend bundling, esbuild for server compilation
- **Development Server**: Express with Vite middleware for hot reloading
- **Database Migrations**: Drizzle Kit for schema management and migrations
- **Type Checking**: Strict TypeScript configuration with path mapping