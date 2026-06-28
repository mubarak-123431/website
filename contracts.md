# Chinar Charity Website - API Contracts & Backend Integration Plan

## Overview

This document outlines the API contracts and backend integration plan for the Chinar charity website. Currently, all data is mocked in `/app/frontend/src/data/mockData.js` and needs to be replaced with actual backend APIs.

## Current Mock Data Structure

### 1. Services

- **Mock Location**: `mockData.js` - `services` array
- **Structure**:
  ```javascript
  {
    id: number,
    title: string,
    description: string,
    icon: string, // Lucide icon name
    slug: string
  }
  ```

### 2. Projects

- **Mock Location**: `mockData.js` - `projects` array
- **Structure**:
  ```javascript
  {
    id: number,
    title: string,
    description: string,
    status: string, // "Completed" | "In Progress"
    progress: number, // 0-100
    image: string // URL
  }
  ```

### 3. Testimonials

- **Mock Location**: `mockData.js` - `testimonials` array
- **Structure**:
  ```javascript
  {
    id: number,
    name: string,
    text: string,
    rating: number, // 1-5
    platform: string, // "Google" | "Facebook"
    avatar: string // URL
  }
  ```

### 4. Hero Slides

- **Mock Location**: `mockData.js` - `heroSlides` array
- **Structure**:
  ```javascript
  {
    id: number,
    title: string,
    subtitle: string,
    impactText: string
  }
  ```

### 5. Statistics

- **Mock Location**: `mockData.js` - `stats` and `yearStats` arrays
- **Structure**:
  ```javascript
  {
    id: number,
    value: number,
    label: string,
    icon: string // Lucide icon name
  }
  ```

### 6. News/Events

- **Mock Location**: `mockData.js` - `newsEvents` array
- **Structure**:
  ```javascript
  {
    id: number,
    title: string,
    description: string,
    image: string, // URL
    date: string, // ISO date
    slug: string
  }
  ```

## API Endpoints to Implement

### Public Endpoints

#### 1. GET /api/services

- **Description**: Fetch all services
- **Response**: Array of service objects
- **Status**: 200 OK

#### 2. GET /api/services/:slug

- **Description**: Fetch single service by slug
- **Response**: Single service object
- **Status**: 200 OK | 404 Not Found

#### 3. GET /api/projects

- **Description**: Fetch all projects
- **Query Params**: `status` (optional): "Completed" | "In Progress"
- **Response**: Array of project objects
- **Status**: 200 OK

#### 4. GET /api/projects/:id

- **Description**: Fetch single project by ID
- **Response**: Single project object
- **Status**: 200 OK | 404 Not Found

#### 5. GET /api/testimonials

- **Description**: Fetch all testimonials
- **Response**: Array of testimonial objects
- **Status**: 200 OK

#### 6. GET /api/hero-slides

- **Description**: Fetch hero carousel slides
- **Response**: Array of hero slide objects
- **Status**: 200 OK

#### 7. GET /api/stats

- **Description**: Fetch statistics
- **Response**: Object containing stats arrays
- **Status**: 200 OK

#### 8. GET /api/news-events

- **Description**: Fetch news and events
- **Response**: Array of news/event objects
- **Status**: 200 OK

#### 9. POST /api/contact

- **Description**: Submit contact form
- **Request Body**:
  ```javascript
  {
    name: string,
    email: string,
    phone: string (optional),
    subject: string,
    message: string
  }
  ```
- **Response**: Success message
- **Status**: 200 OK | 400 Bad Request

#### 10. POST /api/donations (Future)

- **Description**: Process donation
- **Request Body**:
  ```javascript
  {
    amount: number,
    donor_name: string,
    donor_email: string,
    payment_method: string
  }
  ```
- **Response**: Payment confirmation
- **Status**: 200 OK | 400 Bad Request

### Admin Endpoints (Protected)

#### Authentication

- **POST /api/admin/login**
  - Request: `{ password: string }`
  - Response: `{ token: string, user: object }`
  - Status: 200 OK | 401 Unauthorized

#### Services Management

- **POST /api/admin/services**
  - Description: Create new service
  - Auth: Required
  - Request Body: Service object (without id)
  - Response: Created service object
  - Status: 201 Created | 400 Bad Request

- **PUT /api/admin/services/:id**
  - Description: Update service
  - Auth: Required
  - Request Body: Partial service object
  - Response: Updated service object
  - Status: 200 OK | 404 Not Found

- **DELETE /api/admin/services/:id**
  - Description: Delete service
  - Auth: Required
  - Response: Success message
  - Status: 200 OK | 404 Not Found

#### Projects Management

- **POST /api/admin/projects**
  - Description: Create new project
  - Auth: Required
  - Request Body: Project object (without id)
  - Response: Created project object
  - Status: 201 Created | 400 Bad Request

- **PUT /api/admin/projects/:id**
  - Description: Update project
  - Auth: Required
  - Request Body: Partial project object
  - Response: Updated project object
  - Status: 200 OK | 404 Not Found

- **DELETE /api/admin/projects/:id**
  - Description: Delete project
  - Auth: Required
  - Response: Success message
  - Status: 200 OK | 404 Not Found

#### Testimonials Management

- **POST /api/admin/testimonials**
  - Description: Create new testimonial
  - Auth: Required
  - Request Body: Testimonial object (without id)
  - Response: Created testimonial object
  - Status: 201 Created | 400 Bad Request

- **PUT /api/admin/testimonials/:id**
  - Description: Update testimonial
  - Auth: Required
  - Request Body: Partial testimonial object
  - Response: Updated testimonial object
  - Status: 200 OK | 404 Not Found

- **DELETE /api/admin/testimonials/:id**
  - Description: Delete testimonial
  - Auth: Required
  - Response: Success message
  - Status: 200 OK | 404 Not Found

#### Donations Management

- **GET /api/admin/donations**
  - Description: Fetch all donations
  - Auth: Required
  - Response: Array of donation objects
  - Status: 200 OK

## MongoDB Collections Schema

### services

```javascript
{
  _id: ObjectId,
  title: String (required),
  description: String (required),
  icon: String (required),
  slug: String (required, unique),
  created_at: Date,
  updated_at: Date
}
```

### projects

```javascript
{
  _id: ObjectId,
  title: String (required),
  description: String (required),
  status: String (required, enum: ["Completed", "In Progress"]),
  progress: Number (required, min: 0, max: 100),
  image: String (required),
  created_at: Date,
  updated_at: Date
}
```

### testimonials

```javascript
{
  _id: ObjectId,
  name: String (required),
  text: String (required),
  rating: Number (required, min: 1, max: 5),
  platform: String (required, enum: ["Google", "Facebook"]),
  avatar: String (required),
  created_at: Date,
  updated_at: Date
}
```

### hero_slides

```javascript
{
  _id: ObjectId,
  title: String (required),
  subtitle: String (required),
  impact_text: String (required),
  order: Number (required),
  is_active: Boolean (default: true),
  created_at: Date,
  updated_at: Date
}
```

### contact_submissions

```javascript
{
  _id: ObjectId,
  name: String (required),
  email: String (required),
  phone: String,
  subject: String (required),
  message: String (required),
  status: String (enum: ["new", "read", "replied"], default: "new"),
  created_at: Date
}
```

### donations (Future)

```javascript
{
  _id: ObjectId,
  amount: Number (required),
  donor_name: String (required),
  donor_email: String (required),
  payment_method: String (required),
  transaction_id: String,
  status: String (enum: ["pending", "completed", "failed"]),
  created_at: Date
}
```

### admin_users

```javascript
{
  _id: ObjectId,
  username: String (required, unique),
  password: String (required, hashed),
  email: String (required),
  role: String (enum: ["admin", "moderator"]),
  created_at: Date,
  last_login: Date
}
```

## Frontend Integration Plan

### Phase 1: API Service Layer

1. Create `/app/frontend/src/services/api.js` with axios instance
2. Create service-specific files:
   - `/app/frontend/src/services/servicesApi.js`
   - `/app/frontend/src/services/projectsApi.js`
   - `/app/frontend/src/services/testimonialsApi.js`
   - `/app/frontend/src/services/adminApi.js`

### Phase 2: Replace Mock Data

1. Update each component to fetch data from API endpoints
2. Add loading states and error handling
3. Implement data caching where appropriate

### Phase 3: Admin Panel Backend Integration

1. Implement JWT authentication
2. Connect admin CRUD operations to backend
3. Add proper error handling and validation

### Phase 4: Contact Form Integration

1. Connect contact form to backend API
2. Add email notification system (optional)

### Phase 5: Donation Integration (Future)

1. Integrate payment gateway (Stripe/Razorpay)
2. Create donation tracking system

## Notes

- All admin endpoints require JWT authentication
- Use proper error handling and validation on both frontend and backend
- Implement rate limiting for public endpoints
- Add pagination for list endpoints
- Use environment variables for sensitive data
- Current admin password: `admin123` (should be changed in production)
