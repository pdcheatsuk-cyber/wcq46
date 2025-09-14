# Overview

PlayDirty is a full-stack e-commerce web application specializing in gaming enhancement tools, cheats, spoofers, and gaming accounts. The application features a modern React frontend with a dark gaming-themed UI and an Express.js backend API. It provides a complete shopping experience with product browsing, filtering, search functionality, and a custom checkout system supporting cryptocurrency and PayPal payments.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and hot module replacement
- **Styling**: TailwindCSS with shadcn/ui component library providing a comprehensive design system with dark theme and red accent colors
- **State Management**: TanStack Query (React Query) for server state management, caching, and API interactions
- **Routing**: Wouter for lightweight client-side routing with product detail pages and checkout flow
- **Form Handling**: React Hook Form with Zod validation for type-safe form management
- **Component Architecture**: Modular design with reusable UI components, product cards, and filtering systems

## Backend Architecture
- **Runtime**: Node.js with Express.js framework using TypeScript and ES modules
- **API Design**: RESTful API with endpoints for products, search, filtering, and support tickets
- **Storage Layer**: In-memory storage implementation with interface-based design for future database integration
- **Error Handling**: Comprehensive error handling with proper HTTP status codes and logging
- **Development Setup**: Integrated Vite development server with API proxy and hot reload capabilities

## Data Management
- **ORM**: Drizzle ORM configured for PostgreSQL with type-safe schema definitions
- **Database**: PostgreSQL with Neon serverless database connection for production scalability
- **Schema Validation**: Shared TypeScript schemas between client and server using Zod for runtime validation
- **Product Management**: Support for both individual products and product groups with variants (pricing tiers, license types)

## Payment and Checkout System
- **Payment Methods**: Multi-option checkout supporting Bitcoin, Litecoin, and PayPal
- **Product Delivery**: Flexible delivery system supporting downloads, license keys, and account credentials
- **Security**: Cryptocurrency addresses and payment processing with secure transaction handling

## Development Workflow
- **Build System**: Vite for frontend bundling with esbuild for server-side compilation
- **Type Safety**: Full TypeScript coverage across frontend, backend, and shared utilities
- **Development Server**: Unified development experience with API and frontend served together
- **Asset Management**: Static asset serving with proper routing and fallback handling

# External Dependencies

## Core Framework Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL database connection for scalable data persistence
- **drizzle-orm**: Type-safe ORM with PostgreSQL support and migration management
- **@tanstack/react-query**: Powerful data synchronization and caching for React applications

## UI and Design System
- **@radix-ui/***: Comprehensive collection of unstyled, accessible UI primitives for building the component library
- **tailwindcss**: Utility-first CSS framework with custom theme configuration for dark gaming aesthetic
- **class-variance-authority**: Type-safe variant handling for component styling
- **lucide-react**: Modern icon library providing consistent iconography throughout the application

## Form and Validation
- **react-hook-form**: Performant form library with minimal re-renders and TypeScript support
- **@hookform/resolvers**: Resolver library connecting Zod validation with React Hook Form
- **zod**: Runtime type validation ensuring data integrity across the application

## Development and Build Tools
- **vite**: Fast build tool and development server with hot module replacement
- **tsx**: TypeScript execution engine for running server code directly
- **wouter**: Minimalist routing library for client-side navigation
- **@replit/vite-plugin-***: Replit-specific development plugins for enhanced debugging and error handling

## External Services Integration
- **Neon Database**: Serverless PostgreSQL hosting for production database needs
- **Cryptocurrency Support**: Bitcoin and Litecoin payment address integration
- **PayPal Integration**: Alternative payment method with custom note handling for transaction identification