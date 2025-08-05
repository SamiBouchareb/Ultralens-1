# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **Ultralens Morocco**, a B2B platform for contact lenses and optical products targeting the Moroccan market. The project is currently in early development with a basic Next.js foundation but is planned to become a comprehensive B2B marketplace with multi-language support (Arabic, French, English).

**Current State**: Basic Next.js 13.5.1 setup with French content and camera lens theme (to be migrated to contact lens B2B platform)
**Target State**: Full B2B platform with Supabase backend, user authentication, business directory, product catalog, and e-commerce functionality

## Common Commands

```bash
# Development
npm run dev          # Start development server on localhost:3000
npm run build        # Build for production (static export)
npm run start        # Start production server
npm run lint         # Run ESLint

# Note: This project is configured for static export (next.config.js)
# When migrating to full B2B platform, remove `output: 'export'`
```

## Architecture & Key Patterns

### Current Architecture
- **Framework**: Next.js 13.5.1 (App Router)
- **Styling**: Tailwind CSS with custom CSS variables for theme
- **UI Components**: Radix UI components with custom button implementation
- **Typography**: Inter font with CSS variables
- **Config**: Static export enabled, images unoptimized, ESLint disabled during builds

### File Structure
```
app/                    # Next.js App Router
├── layout.tsx         # Root layout with Inter font
├── page.tsx           # Homepage with Header + Hero components
└── globals.css        # Global styles with CSS variables

components/
├── Header.tsx         # Navigation with mobile menu (French content)
├── Hero.tsx           # Landing page hero (French content)
└── ui/
    └── button.tsx     # Custom button component using Radix patterns

lib/
└── utils.ts           # Utility functions (cn function for class merging)

projectinformation/    # Comprehensive project documentation
├── ULTRALENS_PROJECT_SPECIFICATION.md
├── technical-architecture.md
├── database-schema.md
├── api-documentation.md
├── seo-strategy.md
└── deployment-guide.md
```

### Design System
- **Colors**: Currently using black/white/gray theme, planned migration to white/black/green (`#00D084` primary, `#006B3C` secondary)
- **Components**: Radix UI foundation with Tailwind styling
- **Responsive**: Mobile-first approach with responsive breakpoints
- **Accessibility**: Focus on WCAG compliance

### Key Implementation Details

**Styling Pattern**:
- Uses `cn()` utility (clsx + tailwind-merge) for conditional classes
- CSS variables defined in globals.css for consistent theming
- Tailwind config extends with custom colors, animations, and border radius

**Component Pattern**:
- Functional components with TypeScript
- React.forwardRef for reusable components
- Consistent use of Lucide React icons
- Mobile-responsive navigation with state management

**Current Content**: French language content for camera lens business (needs migration to contact lens B2B in Arabic/French/English)

## Migration Roadmap (Based on Project Documentation)

The project needs significant expansion from current basic setup to full B2B platform:

1. **Backend Integration**: Add Supabase for database, authentication, and storage
2. **Authentication**: Implement user registration/login with business profiles
3. **Multi-language**: Add i18n support for Arabic, French, English
4. **Product Catalog**: Build product management system with categories, brands, variants
5. **Business Directory**: Create business registration and directory features  
6. **E-commerce**: Add shopping cart, orders, payment processing
7. **Admin Panel**: Build admin interface for managing users, businesses, products
8. **SEO**: Implement comprehensive SEO strategy for Moroccan market

## Key Configuration Files

- `next.config.js`: Currently set for static export - remove this for full platform
- `tailwind.config.ts`: Extensive theme configuration with CSS variables
- `package.json`: Heavy focus on Radix UI components and form handling libraries
- `tsconfig.json`: Standard TypeScript configuration

## Development Notes

- Project uses comprehensive documentation in `projectinformation/` folder with complete technical specifications
- Current theme and content needs migration from camera lenses to contact lenses B2B
- Static export configuration will need removal when adding dynamic features
- Component architecture is well-structured for scaling to full platform