# 🗄️ Database Schema Design - Ultralens Morocco B2B Platform

## 📋 Overview

This document provides a comprehensive database schema design for the Ultralens Morocco B2B platform using PostgreSQL with Supabase. The schema is designed for scalability, data integrity, and optimal performance.

---

## 🏗️ Database Architecture

### Core Design Principles
- **Normalization**: Proper normalization to reduce data redundancy
- **Scalability**: Designed to handle thousands of businesses and millions of products
- **Security**: Row Level Security (RLS) for multi-tenant architecture
- **Performance**: Strategic indexing and query optimization
- **Audit Trail**: Comprehensive logging and history tracking

---

## 📊 Entity Relationship Diagram

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│      users      │◄────────┤business_profiles│────────►│   locations     │
│                 │         │                 │         │                 │
│ • id (PK)       │         │ • id (PK)       │         │ • id (PK)       │
│ • email         │         │ • user_id (FK)  │         │ • business_id   │
│ • phone         │         │ • business_name │         │ • address       │
│ • user_type     │         │ • type          │         │ • coordinates   │
│ • status        │         │ • verification  │         └─────────────────┘
└─────────────────┘         └─────────────────┘                   │
         │                           │                             │
         │                           │                             │
         ▼                           ▼                             ▼
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│   user_roles    │         │    products     │         │   categories    │
│                 │         │                 │         │                 │
│ • user_id (FK)  │         │ • id (PK)       │         │ • id (PK)       │
│ • role          │         │ • seller_id(FK) │         │ • name          │
│ • permissions   │         │ • category_id   │         │ • parent_id     │
│ • granted_by    │         │ • name          │         │ • slug          │
└─────────────────┘         │ • brand         │         └─────────────────┘
                            │ • price         │                   │
                            │ • stock         │                   │
                            └─────────────────┘                   │
                                     │                             │
                                     │                             │
                                     ▼                             ▼
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│     orders      │         │   order_items   │         │product_variants │
│                 │         │                 │         │                 │
│ • id (PK)       │         │ • id (PK)       │         │ • id (PK)       │
│ • buyer_id (FK) │         │ • order_id (FK) │         │ • product_id    │
│ • seller_id     │         │ • product_id    │         │ • variant_type  │
│ • total_amount  │         │ • quantity      │         │ • variant_value │
│ • status        │         │ • unit_price    │         │ • price_diff    │
└─────────────────┘         └─────────────────┘         └─────────────────┘
```

---

## 📋 Table Definitions

### 1. Users Table
```sql
CREATE TYPE user_type_enum AS ENUM ('individual', 'business', 'admin');
CREATE TYPE user_status_enum AS ENUM ('active', 'pending', 'suspended', 'deleted');

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    password_hash VARCHAR(255),
    user_type user_type_enum DEFAULT 'individual',
    status user_status_enum DEFAULT 'active',
    email_verified BOOLEAN DEFAULT false,
    phone_verified BOOLEAN DEFAULT false,
    last_login_at TIMESTAMP WITH TIME ZONE,
    login_attempts INTEGER DEFAULT 0,
    locked_until TIMESTAMP WITH TIME ZONE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_type_status ON users(user_type, status);
CREATE INDEX idx_users_created_at ON users(created_at);

-- Row Level Security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own profile" ON users
    FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update their own profile" ON users
    FOR UPDATE USING (auth.uid() = id);
```

### 2. Business Profiles Table
```sql
CREATE TYPE business_type_enum AS ENUM ('manufacturer', 'distributor', 'retailer', 'clinic', 'laboratory');
CREATE TYPE verification_status_enum AS ENUM ('pending', 'verified', 'rejected', 'requires_documents');
CREATE TYPE visibility_enum AS ENUM ('public', 'private', 'network_only');

CREATE TABLE business_profiles (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    business_name VARCHAR(255) NOT NULL,
    business_type business_type_enum NOT NULL,
    registration_number VARCHAR(100),
    tax_id VARCHAR(100),
    description TEXT,
    logo_url VARCHAR(500),
    cover_image_url VARCHAR(500),
    website_url VARCHAR(500),
    founded_year INTEGER,
    employee_count INTEGER,
    annual_revenue DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'MAD',
    
    -- Contact Information
    primary_contact_name VARCHAR(255),
    primary_contact_email VARCHAR(255),
    primary_contact_phone VARCHAR(20),
    secondary_contact_name VARCHAR(255),
    secondary_contact_email VARCHAR(255),
    secondary_contact_phone VARCHAR(20),
    
    -- Business Hours
    business_hours JSONB DEFAULT '{}',
    timezone VARCHAR(50) DEFAULT 'Africa/Casablanca',
    
    -- Verification
    verification_status verification_status_enum DEFAULT 'pending',
    verification_documents JSONB DEFAULT '[]',
    verified_at TIMESTAMP WITH TIME ZONE,
    verified_by UUID REFERENCES users(id),
    
    -- Settings
    visibility visibility_enum DEFAULT 'public',
    allows_messages BOOLEAN DEFAULT true,
    allows_reviews BOOLEAN DEFAULT true,
    auto_accept_orders BOOLEAN DEFAULT false,
    
    -- SEO
    seo_slug VARCHAR(255) UNIQUE,
    seo_title VARCHAR(255),
    seo_description TEXT,
    seo_keywords TEXT[],
    
    -- Metadata
    settings JSONB DEFAULT '{}',
    tags TEXT[],
    specializations TEXT[],
    certifications JSONB DEFAULT '[]',
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_business_profiles_user_id ON business_profiles(user_id);
CREATE INDEX idx_business_profiles_type ON business_profiles(business_type);
CREATE INDEX idx_business_profiles_verification ON business_profiles(verification_status);
CREATE INDEX idx_business_profiles_visibility ON business_profiles(visibility);
CREATE INDEX idx_business_profiles_slug ON business_profiles(seo_slug);
CREATE INDEX idx_business_profiles_created_at ON business_profiles(created_at);

-- Full-text search
CREATE INDEX idx_business_profiles_search ON business_profiles 
USING GIN(to_tsvector('english', business_name || ' ' || COALESCE(description, '')));

-- Row Level Security
ALTER TABLE business_profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Public profiles are viewable by everyone" ON business_profiles
    FOR SELECT USING (
        visibility = 'public' 
        OR user_id = auth.uid() 
        OR EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND user_type = 'admin')
    );

CREATE POLICY "Business owners can manage their profiles" ON business_profiles
    FOR ALL USING (user_id = auth.uid());
```

### 3. Business Locations Table
```sql
CREATE TABLE business_locations (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    business_id UUID REFERENCES business_profiles(id) ON DELETE CASCADE,
    location_type VARCHAR(50) DEFAULT 'main', -- main, branch, warehouse, etc.
    
    -- Address Components
    address_line_1 VARCHAR(255) NOT NULL,
    address_line_2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state_province VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(2) DEFAULT 'MA',
    
    -- Geographic Coordinates
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    location_point GEOGRAPHY(POINT, 4326),
    
    -- Contact Information
    phone VARCHAR(20),
    email VARCHAR(255),
    
    -- Business Hours (can override main business hours)
    business_hours JSONB,
    
    -- Status
    is_active BOOLEAN DEFAULT true,
    is_primary BOOLEAN DEFAULT false,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_business_locations_business_id ON business_locations(business_id);
CREATE INDEX idx_business_locations_location ON business_locations USING GIST(location_point);
CREATE INDEX idx_business_locations_city ON business_locations(city);
CREATE INDEX idx_business_locations_country ON business_locations(country);

-- Row Level Security
ALTER TABLE business_locations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Locations are viewable based on business visibility" ON business_locations
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM business_profiles bp 
            WHERE bp.id = business_id 
            AND (bp.visibility = 'public' OR bp.user_id = auth.uid())
        )
    );
```

### 4. Categories Table
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    parent_id UUID REFERENCES categories(id),
    
    -- Display
    image_url VARCHAR(500),
    icon_name VARCHAR(100),
    color_hex VARCHAR(7),
    sort_order INTEGER DEFAULT 0,
    
    -- SEO
    seo_title VARCHAR(255),
    seo_description TEXT,
    seo_keywords TEXT[],
    
    -- Specifications Template
    specification_template JSONB DEFAULT '{}',
    
    -- Status
    is_active BOOLEAN DEFAULT true,
    is_featured BOOLEAN DEFAULT false,
    
    -- Metadata
    product_count INTEGER DEFAULT 0, -- Updated via trigger
    level INTEGER DEFAULT 0, -- Calculated based on parent hierarchy
    path TEXT[], -- Array of parent category names for breadcrumbs
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_categories_parent_id ON categories(parent_id);
CREATE INDEX idx_categories_slug ON categories(slug);
CREATE INDEX idx_categories_active ON categories(is_active);
CREATE INDEX idx_categories_featured ON categories(is_featured);
CREATE INDEX idx_categories_sort_order ON categories(sort_order);

-- Full-text search
CREATE INDEX idx_categories_search ON categories 
USING GIN(to_tsvector('english', name || ' ' || COALESCE(description, '')));
```

### 5. Brands Table
```sql
CREATE TABLE brands (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL UNIQUE,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    logo_url VARCHAR(500),
    website_url VARCHAR(500),
    country_of_origin VARCHAR(2),
    
    -- SEO
    seo_title VARCHAR(255),
    seo_description TEXT,
    seo_keywords TEXT[],
    
    -- Status
    is_active BOOLEAN DEFAULT true,
    is_featured BOOLEAN DEFAULT false,
    
    -- Metadata
    product_count INTEGER DEFAULT 0,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_brands_slug ON brands(slug);
CREATE INDEX idx_brands_active ON brands(is_active);
CREATE INDEX idx_brands_featured ON brands(is_featured);
CREATE INDEX idx_brands_name ON brands(name);
```

### 6. Products Table
```sql
CREATE TYPE product_status_enum AS ENUM ('draft', 'active', 'inactive', 'out_of_stock', 'discontinued');
CREATE TYPE product_condition_enum AS ENUM ('new', 'refurbished', 'used');

CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    seller_id UUID REFERENCES business_profiles(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id),
    brand_id UUID REFERENCES brands(id),
    
    -- Basic Information
    name VARCHAR(255) NOT NULL,
    short_description TEXT,
    description TEXT,
    model_number VARCHAR(100),
    sku VARCHAR(100),
    barcode VARCHAR(100),
    
    -- Pricing
    price DECIMAL(10,2) NOT NULL,
    compare_at_price DECIMAL(10,2), -- Original price for discounts
    cost_price DECIMAL(10,2), -- For margin calculations
    currency VARCHAR(3) DEFAULT 'MAD',
    
    -- Inventory
    stock_quantity INTEGER DEFAULT 0,
    low_stock_threshold INTEGER DEFAULT 10,
    min_order_quantity INTEGER DEFAULT 1,
    max_order_quantity INTEGER,
    stock_management BOOLEAN DEFAULT true,
    allow_backorders BOOLEAN DEFAULT false,
    
    -- Physical Properties
    weight DECIMAL(8,3), -- in kg
    dimensions JSONB, -- {length, width, height, unit}
    condition product_condition_enum DEFAULT 'new',
    
    -- Images and Media
    images JSONB DEFAULT '[]',
    videos JSONB DEFAULT '[]',
    documents JSONB DEFAULT '[]',
    
    -- Specifications (flexible JSON structure)
    specifications JSONB DEFAULT '{}',
    features TEXT[],
    
    -- SEO
    seo_slug VARCHAR(255) UNIQUE,
    seo_title VARCHAR(255),
    seo_description TEXT,
    seo_keywords TEXT[],
    
    -- Status and Visibility
    status product_status_enum DEFAULT 'draft',
    is_featured BOOLEAN DEFAULT false,
    is_digital BOOLEAN DEFAULT false,
    requires_shipping BOOLEAN DEFAULT true,
    
    -- Analytics
    view_count INTEGER DEFAULT 0,
    wishlist_count INTEGER DEFAULT 0,
    order_count INTEGER DEFAULT 0,
    
    -- Search
    search_vector TSVECTOR,
    
    -- Timestamps
    published_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_products_seller_id ON products(seller_id);
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_brand_id ON products(brand_id);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_products_price ON products(price);
CREATE INDEX idx_products_stock ON products(stock_quantity);
CREATE INDEX idx_products_featured ON products(is_featured);
CREATE INDEX idx_products_published_at ON products(published_at);
CREATE INDEX idx_products_created_at ON products(created_at);
CREATE INDEX idx_products_slug ON products(seo_slug);

-- Full-text search index
CREATE INDEX idx_products_search ON products USING GIN(search_vector);

-- Composite indexes for common queries
CREATE INDEX idx_products_category_status_price ON products(category_id, status, price);
CREATE INDEX idx_products_seller_status ON products(seller_id, status);

-- Row Level Security
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Products are viewable by authenticated users" ON products
    FOR SELECT USING (
        status = 'active' 
        AND auth.role() = 'authenticated'
    );

CREATE POLICY "Sellers can manage their own products" ON products
    FOR ALL USING (
        EXISTS (
            SELECT 1 FROM business_profiles 
            WHERE id = seller_id AND user_id = auth.uid()
        )
    );
```

### 7. Product Variants Table
```sql
CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    
    -- Variant Information
    variant_name VARCHAR(255),
    sku VARCHAR(100),
    barcode VARCHAR(100),
    
    -- Variant Options (e.g., {power: "-2.00", diameter: "14.2"})
    options JSONB NOT NULL,
    
    -- Pricing (can override main product price)
    price DECIMAL(10,2),
    compare_at_price DECIMAL(10,2),
    cost_price DECIMAL(10,2),
    
    -- Inventory
    stock_quantity INTEGER DEFAULT 0,
    
    -- Physical Properties
    weight DECIMAL(8,3),
    dimensions JSONB,
    
    -- Images specific to this variant
    images JSONB DEFAULT '[]',
    
    -- Status
    is_active BOOLEAN DEFAULT true,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_product_variants_product_id ON product_variants(product_id);
CREATE INDEX idx_product_variants_sku ON product_variants(sku);
CREATE INDEX idx_product_variants_active ON product_variants(is_active);
CREATE INDEX idx_product_variants_options ON product_variants USING GIN(options);
```

### 8. Orders Table
```sql
CREATE TYPE order_status_enum AS ENUM ('pending', 'confirmed', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded');
CREATE TYPE payment_status_enum AS ENUM ('pending', 'authorized', 'paid', 'failed', 'refunded', 'partially_refunded');
CREATE TYPE payment_method_enum AS ENUM ('credit_card', 'bank_transfer', 'cash_on_delivery', 'digital_wallet');

CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    
    -- Parties
    buyer_id UUID REFERENCES business_profiles(id),
    seller_id UUID REFERENCES business_profiles(id),
    
    -- Order Details
    items JSONB NOT NULL, -- Array of order items
    item_count INTEGER,
    
    -- Pricing
    subtotal DECIMAL(10,2) NOT NULL,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    shipping_cost DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'MAD',
    
    -- Status
    status order_status_enum DEFAULT 'pending',
    payment_status payment_status_enum DEFAULT 'pending',
    payment_method payment_method_enum,
    
    -- Addresses
    shipping_address JSONB,
    billing_address JSONB,
    
    -- Shipping
    shipping_method VARCHAR(100),
    tracking_number VARCHAR(100),
    tracking_url VARCHAR(500),
    
    -- Payment
    payment_reference VARCHAR(255),
    payment_gateway VARCHAR(50),
    payment_gateway_reference VARCHAR(255),
    
    -- Communication
    notes TEXT,
    internal_notes TEXT,
    
    -- Important Dates
    confirmed_at TIMESTAMP WITH TIME ZONE,
    shipped_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    cancelled_at TIMESTAMP WITH TIME ZONE,
    
    -- Metadata
    metadata JSONB DEFAULT '{}',
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_orders_order_number ON orders(order_number);
CREATE INDEX idx_orders_buyer_id ON orders(buyer_id);
CREATE INDEX idx_orders_seller_id ON orders(seller_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_payment_status ON orders(payment_status);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_orders_total_amount ON orders(total_amount);

-- Composite indexes
CREATE INDEX idx_orders_buyer_status_date ON orders(buyer_id, status, created_at DESC);
CREATE INDEX idx_orders_seller_status_date ON orders(seller_id, status, created_at DESC);

-- Row Level Security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own orders" ON orders
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM business_profiles 
            WHERE (id = buyer_id OR id = seller_id) 
            AND user_id = auth.uid()
        )
        OR EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND user_type = 'admin')
    );
```

### 9. Order Items Table
```sql
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    variant_id UUID REFERENCES product_variants(id),
    
    -- Product snapshot at time of order
    product_name VARCHAR(255) NOT NULL,
    product_sku VARCHAR(100),
    variant_options JSONB,
    
    -- Pricing
    unit_price DECIMAL(10,2) NOT NULL,
    quantity INTEGER NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    
    -- Product details at time of order
    product_details JSONB, -- Snapshot of product data
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);
CREATE INDEX idx_order_items_variant_id ON order_items(variant_id);
```

### 10. Reviews and Ratings Table
```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    reviewer_id UUID REFERENCES business_profiles(id),
    reviewee_id UUID REFERENCES business_profiles(id),
    order_id UUID REFERENCES orders(id),
    product_id UUID REFERENCES products(id),
    
    -- Review Content
    rating INTEGER CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(255),
    content TEXT,
    
    -- Status
    is_verified BOOLEAN DEFAULT false,
    is_featured BOOLEAN DEFAULT false,
    status VARCHAR(20) DEFAULT 'published', -- published, pending, rejected
    
    -- Metadata
    helpful_count INTEGER DEFAULT 0,
    reported_count INTEGER DEFAULT 0,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_reviews_reviewer_id ON reviews(reviewer_id);
CREATE INDEX idx_reviews_reviewee_id ON reviews(reviewee_id);
CREATE INDEX idx_reviews_product_id ON reviews(product_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_status ON reviews(status);
CREATE INDEX idx_reviews_created_at ON reviews(created_at);
```

---

## 🔧 Database Functions and Triggers

### 1. Update Search Vector Function
```sql
-- Function to update product search vector
CREATE OR REPLACE FUNCTION update_product_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector := 
        setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.short_description, '')), 'B') ||
        setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'C') ||
        setweight(to_tsvector('english', COALESCE(NEW.sku, '')), 'D');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger for automatic search vector updates
CREATE TRIGGER update_product_search_vector_trigger
    BEFORE INSERT OR UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION update_product_search_vector();
```

### 2. Order Number Generation Function
```sql
-- Function to generate unique order numbers
CREATE OR REPLACE FUNCTION generate_order_number()
RETURNS TEXT AS $$
DECLARE
    order_num TEXT;
    prefix TEXT := 'UL';
    year_part TEXT := EXTRACT(YEAR FROM NOW())::TEXT;
    counter INTEGER;
BEGIN
    -- Get daily counter
    SELECT COALESCE(MAX(
        SUBSTRING(order_number FROM LENGTH(prefix || year_part) + 1)::INTEGER
    ), 0) + 1
    INTO counter
    FROM orders
    WHERE order_number LIKE prefix || year_part || '%'
    AND DATE(created_at) = CURRENT_DATE;
    
    -- Format: UL2024000001
    order_num := prefix || year_part || LPAD(counter::TEXT, 6, '0');
    RETURN order_num;
END;
$$ LANGUAGE plpgsql;

-- Trigger to auto-generate order numbers
CREATE OR REPLACE FUNCTION set_order_number()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.order_number IS NULL THEN
        NEW.order_number := generate_order_number();
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_order_number_trigger
    BEFORE INSERT ON orders
    FOR EACH ROW EXECUTE FUNCTION set_order_number();
```

### 3. Update Timestamps Function
```sql
-- Generic function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all relevant tables
CREATE TRIGGER update_users_updated_at 
    BEFORE UPDATE ON users 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_business_profiles_updated_at 
    BEFORE UPDATE ON business_profiles 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_products_updated_at 
    BEFORE UPDATE ON products 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_orders_updated_at 
    BEFORE UPDATE ON orders 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### 4. Analytics Functions
```sql
-- Function to update product counts in categories
CREATE OR REPLACE FUNCTION update_category_product_count()
RETURNS TRIGGER AS $$
BEGIN
    -- Update count for old category (if UPDATE)
    IF TG_OP = 'UPDATE' AND OLD.category_id IS DISTINCT FROM NEW.category_id THEN
        UPDATE categories 
        SET product_count = (
            SELECT COUNT(*) FROM products 
            WHERE category_id = OLD.category_id AND status = 'active'
        )
        WHERE id = OLD.category_id;
    END IF;
    
    -- Update count for new/current category
    IF TG_OP = 'INSERT' OR TG_OP = 'UPDATE' THEN
        UPDATE categories 
        SET product_count = (
            SELECT COUNT(*) FROM products 
            WHERE category_id = NEW.category_id AND status = 'active'
        )
        WHERE id = NEW.category_id;
    END IF;
    
    -- Update count for deleted product's category
    IF TG_OP = 'DELETE' THEN
        UPDATE categories 
        SET product_count = (
            SELECT COUNT(*) FROM products 
            WHERE category_id = OLD.category_id AND status = 'active'
        )
        WHERE id = OLD.category_id;
    END IF;
    
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_category_product_count_trigger
    AFTER INSERT OR UPDATE OR DELETE ON products
    FOR EACH ROW EXECUTE FUNCTION update_category_product_count();
```

---

## 📊 Views and Materialized Views

### 1. Business Directory View
```sql
CREATE VIEW business_directory AS
SELECT 
    bp.id,
    bp.business_name,
    bp.business_type,
    bp.description,
    bp.logo_url,
    bp.verification_status,
    bp.created_at,
    bl.city,
    bl.country,
    bl.location_point,
    COUNT(p.id) as product_count,
    AVG(r.rating) as average_rating,
    COUNT(r.id) as review_count
FROM business_profiles bp
LEFT JOIN business_locations bl ON bp.id = bl.business_id AND bl.is_primary = true
LEFT JOIN products p ON bp.id = p.seller_id AND p.status = 'active'
LEFT JOIN reviews r ON bp.id = r.reviewee_id AND r.status = 'published'
WHERE bp.visibility = 'public' 
AND bp.verification_status = 'verified'
GROUP BY bp.id, bl.city, bl.country, bl.location_point;
```

### 2. Product Search View
```sql
CREATE VIEW product_search AS
SELECT 
    p.id,
    p.name,
    p.short_description,
    p.price,
    p.currency,
    p.stock_quantity,
    p.images,
    p.seo_slug,
    p.created_at,
    c.name as category_name,
    c.slug as category_slug,
    b.name as brand_name,
    b.slug as brand_slug,
    bp.business_name as seller_name,
    bp.id as seller_id,
    bp.verification_status as seller_verification
FROM products p
LEFT JOIN categories c ON p.category_id = c.id
LEFT JOIN brands b ON p.brand_id = b.id
LEFT JOIN business_profiles bp ON p.seller_id = bp.id
WHERE p.status = 'active' 
AND p.stock_quantity > 0;
```

### 3. Order Analytics Materialized View
```sql
CREATE MATERIALIZED VIEW order_analytics AS
SELECT 
    DATE_TRUNC('day', created_at) as order_date,
    seller_id,
    COUNT(*) as order_count,
    SUM(total_amount) as total_revenue,
    AVG(total_amount) as average_order_value,
    COUNT(DISTINCT buyer_id) as unique_customers
FROM orders
WHERE status NOT IN ('cancelled', 'refunded')
GROUP BY DATE_TRUNC('day', created_at), seller_id;

-- Refresh daily
CREATE OR REPLACE FUNCTION refresh_order_analytics()
RETURNS void AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY order_analytics;
END;
$$ LANGUAGE plpgsql;
```

---

## 🔐 Security Policies

### Advanced RLS Policies
```sql
-- Admin can see everything
CREATE POLICY "Admins can access all data" ON products
    FOR ALL USING (
        EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND user_type = 'admin')
    );

-- Business network visibility
CREATE POLICY "Network members can see network products" ON products
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM business_profiles bp1
            JOIN business_profiles bp2 ON bp1.user_id = auth.uid()
            WHERE bp2.id = seller_id 
            AND bp1.business_type IN ('distributor', 'retailer')
            AND bp2.business_type IN ('manufacturer', 'distributor')
        )
    );

-- Geographic restrictions
CREATE POLICY "Geographic product access" ON products
    FOR SELECT USING (
        NOT EXISTS (
            SELECT 1 FROM business_profiles bp
            JOIN business_locations bl ON bp.id = bl.business_id
            WHERE bp.id = seller_id
            AND bl.country != 'MA' -- Only Morocco-based businesses
        )
    );
```

---

## 📈 Performance Optimizations

### Partitioning Strategy
```sql
-- Partition orders table by created_at (monthly partitions)
CREATE TABLE orders_y2024m01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_y2024m02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Function to create monthly partitions automatically
CREATE OR REPLACE FUNCTION create_monthly_partitions()
RETURNS void AS $$
DECLARE
    start_date DATE;
    end_date DATE;
    table_name TEXT;
BEGIN
    start_date := DATE_TRUNC('month', CURRENT_DATE);
    end_date := start_date + INTERVAL '1 month';
    table_name := 'orders_y' || EXTRACT(YEAR FROM start_date) || 'm' || 
                  LPAD(EXTRACT(MONTH FROM start_date)::TEXT, 2, '0');
    
    EXECUTE format('CREATE TABLE IF NOT EXISTS %I PARTITION OF orders
                    FOR VALUES FROM (%L) TO (%L)',
                   table_name, start_date, end_date);
END;
$$ LANGUAGE plpgsql;
```

### Database Maintenance
```sql
-- Vacuum and analyze function
CREATE OR REPLACE FUNCTION maintain_database()
RETURNS void AS $$
BEGIN
    -- Vacuum frequently updated tables
    VACUUM ANALYZE products;
    VACUUM ANALYZE orders;
    VACUUM ANALYZE business_profiles;
    
    -- Update statistics
    ANALYZE users;
    ANALYZE categories;
    ANALYZE reviews;
    
    -- Refresh materialized views
    REFRESH MATERIALIZED VIEW CONCURRENTLY order_analytics;
END;
$$ LANGUAGE plpgsql;
```

---

## 🔄 Migration Scripts

### Initial Setup Migration
```sql
-- Enable extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "postgis";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create custom types
-- (All the ENUM types defined above)

-- Create tables in order of dependencies
-- (All table creation scripts above)

-- Create indexes
-- (All index creation scripts above)

-- Create functions and triggers
-- (All function and trigger scripts above)

-- Create views
-- (All view creation scripts above)

-- Create initial data
INSERT INTO categories (name, slug, description) VALUES
    ('Daily Lenses', 'daily-lenses', 'Daily disposable contact lenses'),
    ('Weekly Lenses', 'weekly-lenses', 'Weekly disposable contact lenses'),
    ('Monthly Lenses', 'monthly-lenses', 'Monthly disposable contact lenses'),
    ('Specialty Lenses', 'specialty-lenses', 'Specialty and colored contact lenses'),
    ('Lens Care', 'lens-care', 'Contact lens care products and solutions'),
    ('Accessories', 'accessories', 'Contact lens accessories and tools');

INSERT INTO brands (name, slug, description) VALUES
    ('Toriq', 'toriq', 'Premium contact lens brand'),
    ('Acuvue', 'acuvue', 'Johnson & Johnson Vision Care'),
    ('Biofinity', 'biofinity', 'CooperVision premium lenses'),
    ('Air Optix', 'air-optix', 'Alcon breathable contact lenses'),
    ('Proclear', 'proclear', 'CooperVision comfort lenses');
```

---

This comprehensive database schema provides a robust foundation for the Ultralens Morocco B2B platform, ensuring scalability, security, and optimal performance while maintaining data integrity and supporting complex business operations.