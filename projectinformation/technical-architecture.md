# 🏗️ Technical Architecture - Ultralens Morocco B2B Platform

## 📋 Architecture Overview

This document outlines the comprehensive technical architecture for the Ultralens Morocco B2B platform, designed for scalability, security, and optimal performance.

---

## 🎯 System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  Web Browsers  │  Mobile Devices  │  Progressive Web App (PWA)  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         CDN LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│           Vercel Edge Network + Cloudinary CDN                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FRONTEND LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                     Next.js 14 App Router                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Pages     │  │ Components  │  │    State Management     │  │
│  │             │  │             │  │                         │  │
│  │ • Homepage  │  │ • UI Kit    │  │ • Zustand Stores        │  │
│  │ • Products  │  │ • Forms     │  │ • React Query Cache     │  │
│  │ • Stores    │  │ • Charts    │  │ • Local Storage        │  │
│  │ • Admin     │  │ • Maps      │  │ • Session Management    │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API LAYER                                 │
├─────────────────────────────────────────────────────────────────┤
│                    Next.js API Routes                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   REST API  │  │  GraphQL    │  │    Middleware           │  │
│  │             │  │             │  │                         │  │
│  │ • Products  │  │ • Queries   │  │ • Authentication        │  │
│  │ • Orders    │  │ • Mutations │  │ • Rate Limiting         │  │
│  │ • Users     │  │ • Subscript │  │ • CORS                  │  │
│  │ • Stores    │  │             │  │ • Validation            │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BACKEND LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                      Supabase Platform                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ PostgreSQL  │  │    Auth     │  │    Edge Functions       │  │
│  │ Database    │  │             │  │                         │  │
│  │             │  │ • JWT       │  │ • Business Logic        │  │
│  │ • Tables    │  │ • OAuth     │  │ • Payment Processing    │  │
│  │ • Views     │  │ • MFA       │  │ • Email Notifications   │  │
│  │ • Functions │  │ • Policies  │  │ • Data Validation       │  │
│  │ • Triggers  │  │             │  │ • Integrations          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   EXTERNAL SERVICES                             │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Payments   │  │   Storage   │  │    Third Party APIs     │  │
│  │             │  │             │  │                         │  │
│  │ • Stripe    │  │ • Cloudinary│  │ • Google Maps           │  │
│  │ • CMI       │  │ • Supabase  │  │ • Email Services        │  │
│  │ • Bank APIs │  │   Storage   │  │ • SMS Services          │  │
│  │             │  │             │  │ • Analytics             │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Technology Stack Deep Dive

### Frontend Architecture

#### Next.js 14 Configuration
```typescript
// next.config.js
const nextConfig = {
  experimental: {
    appDir: true,
    serverComponents: true,
  },
  images: {
    domains: ['cloudinary.com', 'supabase.co'],
    formats: ['image/webp', 'image/avif'],
  },
  i18n: {
    locales: ['en', 'fr', 'ar'],
    defaultLocale: 'fr',
    localeDetection: false,
  },
  env: {
    SUPABASE_URL: process.env.NEXT_PUBLIC_SUPABASE_URL,
    SUPABASE_ANON_KEY: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
  },
};
```

#### File Structure
```
src/
├── app/                          # Next.js 14 App Router
│   ├── (auth)/                   # Route Groups
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/
│   │   ├── admin/
│   │   ├── profile/
│   │   └── store/
│   ├── products/
│   │   ├── [category]/
│   │   └── [productId]/
│   ├── stores/
│   │   ├── directory/
│   │   └── [storeId]/
│   ├── api/                      # API Routes
│   │   ├── auth/
│   │   ├── products/
│   │   ├── orders/
│   │   └── webhooks/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/                   # Reusable Components
│   ├── ui/                      # Base UI Components
│   ├── forms/                   # Form Components
│   ├── charts/                  # Data Visualization
│   └── layouts/                 # Layout Components
├── lib/                         # Utilities & Configuration
│   ├── supabase/               # Database Client
│   ├── auth/                   # Authentication
│   ├── payments/               # Payment Integration
│   ├── utils/                  # Helper Functions
│   └── validations/            # Zod Schemas
├── hooks/                      # Custom React Hooks
├── store/                      # Zustand State Management
├── types/                      # TypeScript Definitions
└── constants/                  # Application Constants
```

### Backend Architecture

#### Supabase Database Schema
```sql
-- Enable necessary extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "postgis";

-- Users and Authentication
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR UNIQUE NOT NULL,
  phone VARCHAR,
  user_type user_type_enum DEFAULT 'individual',
  status user_status_enum DEFAULT 'active',
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Business Profiles
CREATE TABLE business_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  business_name VARCHAR NOT NULL,
  business_type business_type_enum,
  registration_number VARCHAR,
  tax_id VARCHAR,
  description TEXT,
  logo_url VARCHAR,
  cover_image_url VARCHAR,
  address JSONB,
  contact_info JSONB,
  location GEOGRAPHY(POINT, 4326),
  verification_status verification_status_enum DEFAULT 'pending',
  visibility visibility_enum DEFAULT 'public',
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Product Categories
CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR NOT NULL,
  slug VARCHAR UNIQUE NOT NULL,
  description TEXT,
  parent_id UUID REFERENCES categories(id),
  image_url VARCHAR,
  seo_metadata JSONB,
  sort_order INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Products
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  seller_id UUID REFERENCES business_profiles(id) ON DELETE CASCADE,
  name VARCHAR NOT NULL,
  brand VARCHAR,
  category_id UUID REFERENCES categories(id),
  description TEXT,
  specifications JSONB,
  images JSONB,
  price DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'MAD',
  stock_quantity INTEGER DEFAULT 0,
  min_order_quantity INTEGER DEFAULT 1,
  max_order_quantity INTEGER,
  status product_status_enum DEFAULT 'active',
  seo_slug VARCHAR UNIQUE,
  seo_metadata JSONB,
  search_vector TSVECTOR,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Orders
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  order_number VARCHAR UNIQUE NOT NULL,
  buyer_id UUID REFERENCES business_profiles(id),
  seller_id UUID REFERENCES business_profiles(id),
  items JSONB NOT NULL,
  subtotal DECIMAL(10,2),
  tax_amount DECIMAL(10,2),
  shipping_cost DECIMAL(10,2),
  total_amount DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'MAD',
  status order_status_enum DEFAULT 'pending',
  payment_status payment_status_enum DEFAULT 'pending',
  payment_method VARCHAR,
  shipping_address JSONB,
  billing_address JSONB,
  tracking_info JSONB,
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Row Level Security (RLS) Policies
```sql
-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE business_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- User policies
CREATE POLICY "Users can view their own profile" ON users
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update their own profile" ON users
  FOR UPDATE USING (auth.uid() = id);

-- Business profile policies
CREATE POLICY "Public profiles are viewable by everyone" ON business_profiles
  FOR SELECT USING (
    visibility = 'public' OR 
    user_id = auth.uid() OR
    EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND user_type = 'admin')
  );

-- Product policies
CREATE POLICY "Products are viewable by authenticated users" ON products
  FOR SELECT USING (
    status = 'active' AND
    auth.role() = 'authenticated'
  );

CREATE POLICY "Sellers can manage their own products" ON products
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM business_profiles 
      WHERE id = seller_id AND user_id = auth.uid()
    )
  );
```

---

## 🚀 API Design & Integration

### RESTful API Endpoints

#### Authentication Endpoints
```typescript
// Authentication API Structure
POST   /api/auth/register          // User registration
POST   /api/auth/login             // User login
POST   /api/auth/logout            // User logout
POST   /api/auth/refresh           // Token refresh
POST   /api/auth/forgot-password   // Password reset
POST   /api/auth/verify-email      // Email verification
```

#### Product Management API
```typescript
// Product API Structure
GET    /api/products               // List products with filters
GET    /api/products/:id           // Get single product
POST   /api/products               // Create product (seller only)
PUT    /api/products/:id           // Update product (seller only)
DELETE /api/products/:id           // Delete product (seller only)
GET    /api/products/search        // Search products
GET    /api/products/categories    // Get categories
```

#### Order Management API
```typescript
// Order API Structure
GET    /api/orders                 // List user orders
GET    /api/orders/:id             // Get single order
POST   /api/orders                 // Create new order
PUT    /api/orders/:id/status      // Update order status
POST   /api/orders/:id/cancel      // Cancel order
GET    /api/orders/:id/tracking    // Get tracking info
```

#### Business Directory API
```typescript
// Business API Structure
GET    /api/businesses             // List businesses
GET    /api/businesses/:id         // Get business profile
POST   /api/businesses             // Create business profile
PUT    /api/businesses/:id         // Update business profile
GET    /api/businesses/nearby      // Find nearby businesses
POST   /api/businesses/verify      // Submit verification request
```

### GraphQL Schema (Optional Advanced Queries)
```graphql
type Query {
  products(
    filters: ProductFilters
    pagination: PaginationInput
    sort: SortInput
  ): ProductConnection!
  
  businesses(
    location: LocationInput
    type: BusinessType
    pagination: PaginationInput
  ): BusinessConnection!
  
  orders(
    status: OrderStatus
    dateRange: DateRangeInput
    pagination: PaginationInput
  ): OrderConnection!
}

type Mutation {
  createProduct(input: CreateProductInput!): Product!
  updateProduct(id: ID!, input: UpdateProductInput!): Product!
  createOrder(input: CreateOrderInput!): Order!
  updateOrderStatus(id: ID!, status: OrderStatus!): Order!
}

type Subscription {
  orderStatusChanged(orderId: ID!): OrderStatusUpdate!
  newMessage(conversationId: ID!): Message!
  stockUpdate(productId: ID!): StockUpdate!
}
```

---

## 🔐 Security Architecture

### Authentication & Authorization

#### JWT Token Management
```typescript
// Token Structure
interface JWTPayload {
  sub: string;           // User ID
  email: string;         // User email
  role: 'admin' | 'business' | 'individual';
  permissions: string[]; // Granular permissions
  business_id?: string;  // Associated business ID
  iat: number;          // Issued at
  exp: number;          // Expires at
}

// Middleware Implementation
export async function authMiddleware(req: NextRequest) {
  const token = req.headers.get('authorization')?.replace('Bearer ', '');
  
  if (!token) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  try {
    const payload = await verifyJWT(token);
    req.user = payload;
    return NextResponse.next();
  } catch (error) {
    return NextResponse.json({ error: 'Invalid token' }, { status: 401 });
  }
}
```

#### Role-Based Access Control (RBAC)
```typescript
// Permission Matrix
const PERMISSIONS = {
  ADMIN: [
    'users:read', 'users:write', 'users:delete',
    'products:read', 'products:write', 'products:delete',
    'orders:read', 'orders:write', 'orders:delete',
    'businesses:read', 'businesses:write', 'businesses:verify'
  ],
  BUSINESS: [
    'products:read', 'products:write:own',
    'orders:read:own', 'orders:write:own',
    'profile:read:own', 'profile:write:own'
  ],
  INDIVIDUAL: [
    'products:read',
    'orders:read:own', 'orders:write:own',
    'profile:read:own', 'profile:write:own'
  ]
};

// Permission Check Function
export function hasPermission(
  user: User, 
  permission: string, 
  resource?: any
): boolean {
  const userPermissions = PERMISSIONS[user.role] || [];
  
  if (userPermissions.includes(permission)) {
    return true;
  }
  
  // Check for 'own' permissions
  if (permission.endsWith(':own') && resource?.user_id === user.id) {
    return userPermissions.includes(permission);
  }
  
  return false;
}
```

### Data Encryption & Privacy

#### Database Encryption
```sql
-- Encrypt sensitive data
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypted columns for sensitive data
ALTER TABLE business_profiles 
ADD COLUMN encrypted_tax_id TEXT;

-- Function to encrypt data
CREATE OR REPLACE FUNCTION encrypt_sensitive_data(data TEXT)
RETURNS TEXT AS $$
BEGIN
  RETURN encode(
    encrypt(data::bytea, 'encryption_key', 'aes'),
    'base64'
  );
END;
$$ LANGUAGE plpgsql;
```

#### API Security Headers
```typescript
// Security Headers Middleware
export function securityHeaders() {
  return {
    'X-DNS-Prefetch-Control': 'off',
    'X-Frame-Options': 'SAMEORIGIN',
    'X-Content-Type-Options': 'nosniff',
    'Referrer-Policy': 'origin-when-cross-origin',
    'Content-Security-Policy': [
      "default-src 'self'",
      "script-src 'self' 'unsafe-eval' 'unsafe-inline'",
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' data: https:",
      "font-src 'self' data:",
      "connect-src 'self' https://api.stripe.com https://*.supabase.co"
    ].join('; ')
  };
}
```

---

## 📊 Performance Optimization

### Caching Strategy

#### Multi-Level Caching
```typescript
// Cache Configuration
const cacheConfig = {
  // Browser Cache
  static: {
    maxAge: 31536000, // 1 year for static assets
    immutable: true
  },
  
  // CDN Cache
  api: {
    maxAge: 300,      // 5 minutes for API responses
    swr: 86400        // 24 hours stale-while-revalidate
  },
  
  // Application Cache
  database: {
    ttl: 600,         // 10 minutes for database queries
    maxSize: 100      // Maximum 100MB cache size
  }
};

// Redis Cache Implementation
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export async function getCachedData<T>(
  key: string,
  fetcher: () => Promise<T>,
  ttl: number = 300
): Promise<T> {
  const cached = await redis.get(key);
  
  if (cached) {
    return JSON.parse(cached);
  }
  
  const data = await fetcher();
  await redis.setex(key, ttl, JSON.stringify(data));
  
  return data;
}
```

#### Database Query Optimization
```sql
-- Indexes for Performance
CREATE INDEX CONCURRENTLY idx_products_category_status 
ON products(category_id, status) WHERE status = 'active';

CREATE INDEX CONCURRENTLY idx_products_search 
ON products USING GIN(search_vector);

CREATE INDEX CONCURRENTLY idx_business_location 
ON business_profiles USING GIST(location);

CREATE INDEX CONCURRENTLY idx_orders_buyer_status 
ON orders(buyer_id, status, created_at DESC);

-- Materialized Views for Analytics
CREATE MATERIALIZED VIEW popular_products AS
SELECT 
  p.id,
  p.name,
  p.brand,
  COUNT(oi.product_id) as order_count,
  AVG(oi.price) as avg_price
FROM products p
LEFT JOIN order_items oi ON p.id = oi.product_id
WHERE p.status = 'active'
GROUP BY p.id, p.name, p.brand
ORDER BY order_count DESC;

-- Refresh materialized view hourly
CREATE OR REPLACE FUNCTION refresh_popular_products()
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY popular_products;
END;
$$ LANGUAGE plpgsql;
```

### Image Optimization

#### Cloudinary Configuration
```typescript
// Image Transformation Pipeline
export const imageConfig = {
  cloudName: process.env.CLOUDINARY_CLOUD_NAME,
  transformations: {
    product: {
      thumbnail: 'w_300,h_300,c_fill,f_auto,q_auto',
      medium: 'w_600,h_600,c_fill,f_auto,q_auto',
      large: 'w_1200,h_1200,c_fill,f_auto,q_auto'
    },
    profile: {
      avatar: 'w_150,h_150,c_fill,g_face,f_auto,q_auto',
      cover: 'w_1200,h_400,c_fill,f_auto,q_auto'
    }
  }
};

// Next.js Image Component Wrapper
export function OptimizedImage({ 
  src, 
  alt, 
  size = 'medium',
  ...props 
}) {
  const transformation = imageConfig.transformations.product[size];
  const optimizedSrc = `https://res.cloudinary.com/${imageConfig.cloudName}/image/upload/${transformation}/${src}`;
  
  return (
    <Image
      src={optimizedSrc}
      alt={alt}
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQ..."
      {...props}
    />
  );
}
```

---

## 🌐 Internationalization (i18n) Architecture

### Multi-language Support
```typescript
// i18n Configuration
export const i18nConfig = {
  locales: ['en', 'fr', 'ar'],
  defaultLocale: 'fr',
  localeDetection: false,
  domains: [
    {
      domain: 'ultralens.ma',
      defaultLocale: 'fr'
    },
    {
      domain: 'en.ultralens.ma',
      defaultLocale: 'en'
    }
  ]
};

// RTL Support for Arabic
export function getDirectionForLocale(locale: string): 'ltr' | 'rtl' {
  return locale === 'ar' ? 'rtl' : 'ltr';
}
```

### Translation Management
```typescript
// Translation Keys Structure
interface Translations {
  common: {
    buttons: {
      save: string;
      cancel: string;
      submit: string;
    };
    navigation: {
      home: string;
      products: string;
      stores: string;
      about: string;
    };
  };
  products: {
    title: string;
    description: string;
    price: string;
    addToCart: string;
  };
  business: {
    registration: {
      title: string;
      businessName: string;
      contactInfo: string;
    };
  };
}
```

---

## 📱 Mobile & Progressive Web App (PWA)

### PWA Configuration
```typescript
// next-pwa configuration
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  runtimeCaching: [
    {
      urlPattern: /^https?.*$/,
      handler: 'NetworkFirst',
      options: {
        cacheName: 'offlineCache',
        expiration: {
          maxEntries: 200,
          maxAgeSeconds: 86400
        }
      }
    }
  ]
});

// Service Worker Features
const swConfig = {
  features: [
    'offline-fallback',
    'push-notifications',
    'background-sync',
    'cache-api-responses'
  ]
};
```

### Mobile-Specific Features
```typescript
// Touch Gestures for Mobile
export function useTouchGestures() {
  const [touchStart, setTouchStart] = useState(null);
  const [touchEnd, setTouchEnd] = useState(null);

  const minSwipeDistance = 50;

  const onTouchStart = (e) => {
    setTouchEnd(null);
    setTouchStart(e.targetTouches[0].clientX);
  };

  const onTouchMove = (e) => setTouchEnd(e.targetTouches[0].clientX);

  const onTouchEnd = () => {
    if (!touchStart || !touchEnd) return;
    const distance = touchStart - touchEnd;
    const isLeftSwipe = distance > minSwipeDistance;
    const isRightSwipe = distance < -minSwipeDistance;

    return { isLeftSwipe, isRightSwipe };
  };

  return { onTouchStart, onTouchMove, onTouchEnd };
}
```

---

## 🔍 Search & Analytics Architecture

### Full-Text Search Implementation
```sql
-- Search Configuration
CREATE TEXT SEARCH CONFIGURATION ultralens_search (COPY = simple);

-- Update search vectors
CREATE OR REPLACE FUNCTION update_product_search_vector()
RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector := 
    setweight(to_tsvector('ultralens_search', COALESCE(NEW.name, '')), 'A') ||
    setweight(to_tsvector('ultralens_search', COALESCE(NEW.brand, '')), 'B') ||
    setweight(to_tsvector('ultralens_search', COALESCE(NEW.description, '')), 'C');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger for automatic search vector updates
CREATE TRIGGER update_product_search_vector_trigger
  BEFORE INSERT OR UPDATE ON products
  FOR EACH ROW EXECUTE FUNCTION update_product_search_vector();
```

### Analytics Implementation
```typescript
// Custom Analytics Tracking
export class UltralensAnalytics {
  private static instance: UltralensAnalytics;
  
  static getInstance(): UltralensAnalytics {
    if (!UltralensAnalytics.instance) {
      UltralensAnalytics.instance = new UltralensAnalytics();
    }
    return UltralensAnalytics.instance;
  }
  
  track(event: string, properties: Record<string, any>) {
    // Send to multiple analytics providers
    this.sendToGoogleAnalytics(event, properties);
    this.sendToMixpanel(event, properties);
    this.sendToCustomAnalytics(event, properties);
  }
  
  private sendToGoogleAnalytics(event: string, properties: any) {
    if (typeof gtag !== 'undefined') {
      gtag('event', event, properties);
    }
  }
  
  private sendToMixpanel(event: string, properties: any) {
    if (typeof mixpanel !== 'undefined') {
      mixpanel.track(event, properties);
    }
  }
  
  private sendToCustomAnalytics(event: string, properties: any) {
    fetch('/api/analytics', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ event, properties, timestamp: Date.now() })
    });
  }
}
```

---

## 🚀 Deployment & Infrastructure

### Vercel Deployment Configuration
```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/next"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/$1"
    }
  ],
  "env": {
    "NODE_ENV": "production",
    "DATABASE_URL": "@database-url",
    "NEXTAUTH_SECRET": "@nextauth-secret"
  },
  "functions": {
    "app/api/**/*.js": {
      "maxDuration": 30
    }
  }
}
```

### Environment Configuration
```bash
# Development Environment
NODE_ENV=development
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Database
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Authentication
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:3000

# Payment Processing
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# External Services
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
RESEND_API_KEY=your_resend_key
FROM_EMAIL=noreply@ultralens.ma

# Analytics
GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
MIXPANEL_TOKEN=your_mixpanel_token
```

---

This technical architecture provides a comprehensive foundation for building a scalable, secure, and high-performance B2B platform for Ultralens Morocco. The architecture is designed to handle growth, maintain security, and provide excellent user experience across all devices and use cases.