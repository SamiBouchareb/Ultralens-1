# 🚀 Deployment & Configuration Guide - Ultralens Morocco B2B Platform

## 📋 Overview

This comprehensive deployment guide covers the complete setup, configuration, and deployment process for the Ultralens Morocco B2B platform across development, staging, and production environments.

---

## 🏗️ Infrastructure Overview

### Architecture Components
```
┌─────────────────────────────────────────────────────────────────┐
│                        PRODUCTION ARCHITECTURE                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   CDN       │    │  Frontend   │    │    Backend          │  │
│  │             │    │             │    │                     │  │
│  │ Cloudflare  │───▶│  Vercel     │───▶│   Supabase          │  │
│  │ - Caching   │    │ - Next.js   │    │ - PostgreSQL       │  │
│  │ - DDoS      │    │ - Edge Fns  │    │ - Auth              │  │
│  │ - SSL       │    │ - Analytics │    │ - Storage           │  │
│  └─────────────┘    └─────────────┘    │ - Edge Functions    │  │
│                                        └─────────────────────┘  │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Images    │    │  Payments   │    │    Monitoring       │  │
│  │             │    │             │    │                     │  │
│  │ Cloudinary  │    │   Stripe    │    │   Sentry + Vercel   │  │
│  │ - Transform │    │ - Cards     │    │ - Error Tracking    │  │
│  │ - Optimize  │    │ - Webhooks  │    │ - Performance       │  │
│  │ - Deliver   │    │ - Billing   │    │ - Analytics         │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Environment Setup

### Development Environment

#### Prerequisites
```bash
# System Requirements
- Node.js 18.17.0 or higher
- npm 9.x or yarn 1.22.x
- Git 2.34.0 or higher
- VSCode (recommended)

# Check versions
node --version
npm --version
git --version
```

#### Local Development Setup
```bash
# 1. Clone the repository
git clone https://github.com/ultralens/ultralens-morocco.git
cd ultralens-morocco

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local

# 4. Configure environment variables (see Environment Variables section)
nano .env.local

# 5. Initialize database (if using local Supabase)
npx supabase start
npx supabase db reset

# 6. Start development server
npm run dev

# 7. Open browser
# http://localhost:3000
```

#### Development Environment Variables
```bash
# .env.local (Development)
NODE_ENV=development
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Database (Supabase)
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_local_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_local_service_role_key

# Authentication
NEXTAUTH_SECRET=your_development_secret
NEXTAUTH_URL=http://localhost:3000

# External Services (Use test/sandbox keys)
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_test_...

CLOUDINARY_CLOUD_NAME=your_dev_cloud_name
CLOUDINARY_API_KEY=your_dev_api_key
CLOUDINARY_API_SECRET=your_dev_api_secret

# Email (Development)
RESEND_API_KEY=your_test_resend_key
FROM_EMAIL=dev@ultralens.ma

# Analytics (Development - separate properties)
GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
MIXPANEL_TOKEN=your_dev_mixpanel_token

# Debug
DEBUG=true
LOG_LEVEL=debug
```

### Staging Environment

#### Staging Configuration
```bash
# .env.staging
NODE_ENV=staging
NEXT_PUBLIC_APP_URL=https://staging.ultralens.ma

# Database (Staging Supabase Project)
NEXT_PUBLIC_SUPABASE_URL=https://staging-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=staging_anon_key
SUPABASE_SERVICE_ROLE_KEY=staging_service_role_key

# Authentication
NEXTAUTH_SECRET=staging_secure_secret
NEXTAUTH_URL=https://staging.ultralens.ma

# External Services (Staging/Test Mode)
STRIPE_PUBLIC_KEY=pk_test_staging_...
STRIPE_SECRET_KEY=sk_test_staging_...
STRIPE_WEBHOOK_SECRET=whsec_staging_...

CLOUDINARY_CLOUD_NAME=ultralens-staging
CLOUDINARY_API_KEY=staging_api_key
CLOUDINARY_API_SECRET=staging_api_secret

# Email
RESEND_API_KEY=staging_resend_key
FROM_EMAIL=staging@ultralens.ma

# Analytics
GOOGLE_ANALYTICS_ID=G-STAGING-ID
MIXPANEL_TOKEN=staging_mixpanel_token

# Performance
SENTRY_DSN=https://staging@sentry.io/project
SENTRY_ENVIRONMENT=staging

# Debug
DEBUG=false
LOG_LEVEL=info
```

### Production Environment

#### Production Configuration
```bash
# .env.production
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://ultralens.ma

# Database (Production Supabase)
NEXT_PUBLIC_SUPABASE_URL=https://ultralens-prod.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=prod_anon_key
SUPABASE_SERVICE_ROLE_KEY=prod_service_role_key

# Authentication
NEXTAUTH_SECRET=ultra_secure_production_secret
NEXTAUTH_URL=https://ultralens.ma

# External Services (Production)
STRIPE_PUBLIC_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_live_...

CLOUDINARY_CLOUD_NAME=ultralens-production
CLOUDINARY_API_KEY=prod_api_key
CLOUDINARY_API_SECRET=prod_api_secret

# Email
RESEND_API_KEY=prod_resend_key
FROM_EMAIL=noreply@ultralens.ma

# Analytics
GOOGLE_ANALYTICS_ID=G-PRODUCTION-ID
MIXPANEL_TOKEN=prod_mixpanel_token

# Monitoring
SENTRY_DSN=https://production@sentry.io/project
SENTRY_ENVIRONMENT=production

# Performance
DEBUG=false
LOG_LEVEL=warn
REDIS_URL=redis://production-redis:6379
```

---

## 🗄️ Database Setup & Migration

### Supabase Project Configuration

#### 1. Create Supabase Projects
```bash
# Install Supabase CLI
npm install -g supabase

# Login to Supabase
supabase login

# Create projects (via Supabase Dashboard or CLI)
# - ultralens-dev (Development)
# - ultralens-staging (Staging)  
# - ultralens-prod (Production)
```

#### 2. Database Schema Migration
```sql
-- Migration: 001_initial_schema.sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "postgis";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create custom types (from database-schema.md)
CREATE TYPE user_type_enum AS ENUM ('individual', 'business', 'admin');
CREATE TYPE user_status_enum AS ENUM ('active', 'pending', 'suspended', 'deleted');
-- ... (all other types from schema)

-- Create tables (full schema from database-schema.md)
-- Users table, Business profiles, Products, Orders, etc.

-- Create indexes
-- All indexes from database-schema.md

-- Create functions and triggers
-- All functions from database-schema.md

-- Insert initial data
INSERT INTO categories (name, slug, description) VALUES
    ('Daily Lenses', 'daily-lenses', 'Daily disposable contact lenses'),
    ('Weekly Lenses', 'weekly-lenses', 'Weekly disposable contact lenses'),
    -- ... (all initial data)
```

#### 3. Run Migrations
```bash
# Development
supabase db reset --project-ref your-dev-project-ref

# Staging
supabase db reset --project-ref your-staging-project-ref

# Production (careful!)
supabase db push --project-ref your-prod-project-ref
```

### Database Backup Strategy
```bash
# Automated daily backups
#!/bin/bash
# backup-database.sh

PROJECT_REF="your-prod-project-ref"
BACKUP_DIR="/backups/ultralens"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup
pg_dump "postgresql://postgres:[password]@db.[project].supabase.co:5432/postgres" \
  > "$BACKUP_DIR/ultralens_backup_$DATE.sql"

# Compress backup
gzip "$BACKUP_DIR/ultralens_backup_$DATE.sql"

# Upload to cloud storage (optional)
aws s3 cp "$BACKUP_DIR/ultralens_backup_$DATE.sql.gz" \
  "s3://ultralens-backups/database/"

# Cleanup old backups (keep last 30 days)
find $BACKUP_DIR -name "*.sql.gz" -mtime +30 -delete
```

---

## 🚀 Deployment Configurations

### Vercel Deployment

#### Project Configuration
```json
// vercel.json
{
  "version": 2,
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "installCommand": "npm ci",
  "devCommand": "npm run dev",
  
  "env": {
    "NODE_ENV": "production",
    "NEXT_PUBLIC_APP_URL": "https://ultralens.ma"
  },
  
  "build": {
    "env": {
      "NODE_ENV": "production"
    }
  },
  
  "functions": {
    "app/api/**/*.js": {
      "maxDuration": 30
    },
    "app/api/webhooks/**/*.js": {
      "maxDuration": 60
    }
  },
  
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "origin-when-cross-origin"
        }
      ]
    },
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Access-Control-Allow-Origin",
          "value": "https://ultralens.ma"
        },
        {
          "key": "Access-Control-Allow-Methods",
          "value": "GET, POST, PUT, DELETE, OPTIONS"
        },
        {
          "key": "Access-Control-Allow-Headers",
          "value": "Content-Type, Authorization"
        }
      ]
    }
  ],
  
  "redirects": [
    {
      "source": "/products/category/:slug",
      "destination": "/products/categories/:slug",
      "permanent": true
    },
    {
      "source": "/business/:slug",
      "destination": "/businesses/:slug",  
      "permanent": true
    }
  ],
  
  "rewrites": [
    {
      "source": "/sitemap.xml",
      "destination": "/api/sitemap"
    },
    {
      "source": "/robots.txt",
      "destination": "/api/robots"
    }
  ]
}
```

#### Deployment Scripts
```json
// package.json scripts
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit",
    "test": "jest",
    "test:e2e": "playwright test",
    
    // Deployment scripts
    "deploy:staging": "vercel --target staging",
    "deploy:production": "vercel --prod",
    "promote:staging": "vercel promote --target production",
    
    // Database scripts
    "db:generate": "supabase gen types typescript --project-ref $SUPABASE_PROJECT_REF > types/database.ts",
    "db:migrate": "supabase db push",
    "db:reset": "supabase db reset",
    "db:backup": "./scripts/backup-database.sh",
    
    // Maintenance
    "analyze": "cross-env ANALYZE=true next build",
    "lighthouse": "lhci autorun"
  }
}
```

### CI/CD Pipeline

#### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy to Vercel

on:
  push:
    branches: [main, staging]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run type check
        run: npm run type-check
      
      - name: Run linting
        run: npm run lint
      
      - name: Run tests
        run: npm run test
        env:
          NODE_ENV: test
      
      - name: Run E2E tests
        run: npm run test:e2e
        env:
          NODE_ENV: test
          NEXT_PUBLIC_APP_URL: http://localhost:3000

  deploy-staging:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/staging'
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Staging
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--target staging'

  deploy-production:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Production
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
      
      - name: Run Lighthouse CI
        run: |
          npm install -g @lhci/cli
          lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
      
      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          channel: '#deployments'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

---

## 🔐 Security Configuration

### SSL/TLS Setup
```bash
# Cloudflare SSL Configuration
# 1. Full (strict) SSL/TLS encryption mode
# 2. Always Use HTTPS: On
# 3. HTTP Strict Transport Security (HSTS): Enabled
# 4. Minimum TLS Version: 1.2

# Custom SSL Certificate (Optional)
# Upload custom certificate to Cloudflare
# Configure certificate chains
```

### Security Headers
```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const response = NextResponse.next();
  
  // Security headers
  response.headers.set('X-DNS-Prefetch-Control', 'off');
  response.headers.set('X-Frame-Options', 'SAMEORIGIN');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  
  // CSP Header
  const cspHeader = `
    default-src 'self';
    script-src 'self' 'unsafe-eval' 'unsafe-inline' https://www.google-analytics.com https://www.googletagmanager.com;
    style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
    img-src 'self' blob: data: https://res.cloudinary.com https://www.google-analytics.com;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' https://api.stripe.com https://*.supabase.co https://www.google-analytics.com;
    frame-src https://js.stripe.com;
  `.replace(/\s{2,}/g, ' ').trim();
  
  response.headers.set('Content-Security-Policy', cspHeader);
  
  return response;
}

export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
};
```

### Environment Variable Security
```bash
# Encrypted secrets management
# Use Vercel's encrypted environment variables
# Never commit secrets to version control

# Secret rotation schedule
NEXTAUTH_SECRET=rotated_monthly
SUPABASE_SERVICE_ROLE_KEY=rotated_quarterly  
STRIPE_SECRET_KEY=rotated_annually
DATABASE_PASSWORD=rotated_quarterly

# API key restrictions
# Restrict API keys by domain/IP
# Use least-privilege access
# Monitor API usage
```

---

## 📊 Monitoring & Analytics Setup

### Application Monitoring
```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  
  // Performance monitoring
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
  
  // Error filtering
  beforeSend(event, hint) {
    // Filter out known issues
    if (event.exception) {
      const error = hint.originalException;
      if (error && error.message?.includes('Non-Error promise rejection')) {
        return null;
      }
    }
    return event;
  },
  
  // Custom tags
  initialScope: {
    tags: {
      component: 'ultralens-frontend'
    }
  }
});
```

### Performance Monitoring
```typescript
// lib/analytics.ts
import { Analytics } from '@vercel/analytics/react';
import { SpeedInsights } from '@vercel/speed-insights/next';

export function AnalyticsProviders({ children }: { children: React.ReactNode }) {
  return (
    <>
      {children}
      <Analytics />
      <SpeedInsights />
    </>
  );
}

// Custom performance tracking
export function trackPerformance(name: string, duration: number) {
  // Send to custom analytics
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('event', 'timing_complete', {
      name: name,
      value: Math.round(duration)
    });
  }
}
```

### Health Checks
```typescript
// pages/api/health.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { createClient } from '@supabase/supabase-js';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  const checks = {
    timestamp: new Date().toISOString(),
    status: 'healthy',
    version: process.env.npm_package_version,
    environment: process.env.NODE_ENV,
    checks: {
      database: 'unknown',
      external_apis: 'unknown'
    }
  };
  
  try {
    // Database health check
    const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    );
    
    const { error } = await supabase
      .from('users')
      .select('count')
      .limit(1);
    
    checks.checks.database = error ? 'unhealthy' : 'healthy';
    
    // External API checks
    const stripeCheck = await fetch('https://api.stripe.com/v1/charges', {
      headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` }
    });
    
    checks.checks.external_apis = stripeCheck.ok ? 'healthy' : 'degraded';
    
  } catch (error) {
    checks.status = 'unhealthy';
    checks.checks.database = 'unhealthy';
  }
  
  const statusCode = checks.status === 'healthy' ? 200 : 503;
  res.status(statusCode).json(checks);
}
```

---

## 🔄 Backup & Disaster Recovery

### Backup Strategy
```bash
#!/bin/bash
# comprehensive-backup.sh

# Database backup
echo "Starting database backup..."
pg_dump $DATABASE_URL > "backups/db_$(date +%Y%m%d_%H%M%S).sql"

# File storage backup (if using local storage)
echo "Backing up uploaded files..."
aws s3 sync uploads/ s3://ultralens-backups/files/ --delete

# Configuration backup
echo "Backing up configuration..."
tar -czf "backups/config_$(date +%Y%m%d_%H%M%S).tar.gz" \
    .env.production \
    vercel.json \
    next.config.js

# Upload backups to multiple locations
echo "Uploading to cloud storage..."
aws s3 sync backups/ s3://ultralens-backups/daily/
rsync -av backups/ backup-server:/ultralens-backups/

echo "Backup completed successfully"
```

### Disaster Recovery Plan
```yaml
# disaster-recovery.yml
recovery_procedures:
  database_failure:
    steps:
      - "Identify latest healthy backup"
      - "Provision new database instance"
      - "Restore from backup"
      - "Update connection strings"
      - "Verify data integrity"
    rto: "2 hours"  # Recovery Time Objective
    rpo: "1 hour"   # Recovery Point Objective
  
  application_failure:
    steps:
      - "Check Vercel deployment status"
      - "Rollback to previous deployment"
      - "Verify functionality"
      - "Update DNS if needed"
    rto: "15 minutes"
    rpo: "0 minutes"
  
  complete_outage:
    steps:
      - "Activate maintenance page"
      - "Assess damage scope"
      - "Deploy to backup infrastructure"
      - "Restore database"
      - "Update DNS records"
      - "Communicate with users"
    rto: "4 hours"
    rpo: "4 hours"
```

---

## 📋 Pre-Launch Checklist

### Development Checklist
```markdown
## Code Quality
- [ ] All TypeScript errors resolved
- [ ] ESLint warnings addressed
- [ ] Unit tests passing (>80% coverage)
- [ ] E2E tests passing
- [ ] Performance audits completed

## Security
- [ ] Environment variables secured
- [ ] API endpoints authenticated
- [ ] Input validation implemented
- [ ] XSS protection enabled
- [ ] CSRF protection configured

## SEO & Performance
- [ ] Meta tags implemented
- [ ] Schema.org markup added
- [ ] Core Web Vitals optimized
- [ ] Lighthouse score >90
- [ ] Image optimization enabled

## Functionality
- [ ] User registration/authentication
- [ ] Product browsing and search
- [ ] Shopping cart functionality
- [ ] Order placement
- [ ] Payment processing
- [ ] Email notifications
- [ ] Admin panel features
```

### Production Checklist
```markdown
## Infrastructure
- [ ] Production database configured
- [ ] CDN configured (Cloudflare)
- [ ] SSL certificates active
- [ ] Domain DNS configured
- [ ] Monitoring tools active

## Third-party Services
- [ ] Stripe live keys configured
- [ ] Email service configured
- [ ] Analytics tracking active
- [ ] Error monitoring active
- [ ] Backup systems active

## Legal & Compliance
- [ ] Privacy policy published
- [ ] Terms of service published
- [ ] Cookie consent implemented
- [ ] GDPR compliance verified
- [ ] Morocco regulatory compliance

## Launch Preparation
- [ ] Staging environment testing
- [ ] Load testing completed
- [ ] Backup procedures tested
- [ ] Rollback plan prepared
- [ ] Support documentation ready
```

---

## 🚨 Troubleshooting Guide

### Common Issues

#### Build Failures
```bash
# Issue: TypeScript compilation errors
# Solution:
npm run type-check
# Fix type errors and rebuild

# Issue: Missing environment variables
# Solution:
cp .env.example .env.local
# Configure all required variables

# Issue: Dependency conflicts
# Solution:
rm -rf node_modules package-lock.json
npm install
```

#### Runtime Issues
```bash
# Issue: Database connection failures
# Check: Environment variables
echo $NEXT_PUBLIC_SUPABASE_URL
echo $SUPABASE_SERVICE_ROLE_KEY

# Check: Network connectivity
curl -I $NEXT_PUBLIC_SUPABASE_URL

# Issue: Authentication problems
# Check: JWT configuration
# Verify: NextAuth configuration
# Test: Login flow in incognito mode
```

#### Performance Issues
```bash
# Issue: Slow page loads
# Solution: Enable caching
# Check: Image optimization
# Verify: Database query efficiency

# Issue: High memory usage
# Solution: Optimize bundle size
npm run analyze
# Check: Memory leaks in React components
```

### Emergency Procedures
```bash
# Emergency rollback
vercel rollback https://ultralens.ma --token $VERCEL_TOKEN

# Database emergency readonly mode
# Connect to Supabase dashboard
# Enable read-only mode temporarily

# Emergency maintenance page
# Update DNS to point to maintenance page
# Or use Cloudflare maintenance mode
```

---

## 📞 Support & Maintenance

### Support Contacts
```yaml
infrastructure:
  vercel_support: "Vercel Support Portal"
  supabase_support: "Supabase Support"
  cloudflare_support: "Cloudflare Support"

development:
  lead_developer: "lead@ultralens.ma"
  devops_engineer: "devops@ultralens.ma" 
  technical_lead: "tech@ultralens.ma"

business:
  project_manager: "pm@ultralens.ma"
  business_owner: "owner@ultralens.ma"
```

### Maintenance Schedule
```yaml
daily:
  - "Monitor application health"
  - "Review error logs"
  - "Check backup completion"
  - "Monitor performance metrics"

weekly:
  - "Review security alerts"
  - "Update dependencies"
  - "Performance optimization"
  - "Content updates"

monthly:
  - "Security audit"
  - "Backup testing"
  - "Performance review"
  - "Infrastructure review"

quarterly:
  - "Disaster recovery testing"
  - "Security penetration testing"
  - "Architecture review"
  - "Cost optimization"
```

---

This comprehensive deployment guide ensures smooth deployment, operation, and maintenance of the Ultralens Morocco B2B platform across all environments with proper security, monitoring, and disaster recovery procedures in place.