# AÛRA — AI-Powered Luxury Beauty Concierge Platform

\<p align="center">
&#x20; \<img src="./screenshots/hero.png" width="100%">
\</p>

\<p align="center">
&#x20; \<strong>Luxury Beauty Discovery • AI Concierge • Salon Marketplace • Beauty Marketplace • Editorial Beauty Journal\</strong>
\</p>

\<p align="center">
&#x20; \<a href="[https://aura-pearl-six.vercel.app/](https://aura-pearl-six.vercel.app/)">Live Application\</a> |
&#x20; \<a href="[https://github.com/tejashree2405/aura](https://github.com/tejashree2405/aura)">Source Code\</a>
\</p>

---

## Live Demo

### Frontend

[https://aura-pearl-six.vercel.app/](https://aura-pearl-six.vercel.app/)

### Backend API

[https://aura-backend-rbpm.onrender.com/health](https://aura-backend-rbpm.onrender.com/health)

### GitHub Repository

[https://github.com/tejashree2405/aura](https://github.com/tejashree2405/aura)

---

# Overview

AÛRA is a full-stack AI-powered luxury beauty concierge platform that combines:

- AI Beauty Consultation
- Personalized Beauty Profiles
- Salon Discovery & Booking
- Premium Beauty Marketplace
- Beauty Editorial Journal
- Order & Appointment Management
- Profile Personalization
- Admin Management System

The platform is designed around a luxury editorial experience inspired by brands such as Vogue, Dior Beauty, Aesop, and modern concierge services.

---

# Problem Statement

Beauty recommendations are often fragmented across:

- Search engines
- Salon websites
- Product marketplaces
- Social media platforms
- Beauty blogs

Users struggle to receive personalized recommendations tailored to their unique beauty concerns and preferences.

AÛRA solves this by centralizing beauty discovery, recommendations, consultation, and management into a single intelligent platform.

---

# Key Features

## Authentication System

Secure user authentication powered by JWT and HTTP-only cookies.

### Features

- User Registration
- User Login
- User Logout
- Protected Routes
- Persistent Sessions
- User Profile Management

\<p align="center">   \<img src="./screenshots/login.png" width="48%"> \</p>

---

## AI Beauty Concierge

The core feature of AÛRA.

Users can interact with an intelligent beauty concierge capable of providing:

- Personalized skincare guidance
- Haircare recommendations
- Salon suggestions
- Bridal beauty consultations
- Product pairing assistance
- Wellness ritual planning

### Features

- AI-powered conversational assistance
- Conversation History
- Session Management
- Search Previous Consultations
- Beauty Profile Integration
- Persistent AI Conversations
- Role-based AI assistance for users, salons, and administrators

\<p align="center">
&#x20; \<img src="./screenshots/ai-home.png" width="100%">
\</p>

\<p align="center">
&#x20; \<img src="./screenshots/ai-chat.png" width="100%">
\</p>

---

## Salon Discovery Platform

Luxury salon marketplace experience.

### Features

- Browse Salons
- Salon Detail Pages
- Service Listings
- Contact Information
- Appointment Booking
- Personalized Recommendations

\<p align="center">
&#x20; \<img src="./screenshots/salons.png" width="100%">
\</p>

\<p align="center">
&#x20; \<img src="./screenshots/salon-detail.png" width="100%">
\</p>

---

## Beauty Marketplace

Curated beauty product discovery and management.

### Features

- Product Catalog
- Product Detail Pages
- Product Categories
- Product Filtering
- Shopping Experience
- Order Creation

\<p align="center">
&#x20; \<img src="./screenshots/products.png" width="100%">
\</p>

\<p align="center">
&#x20; \<img src="./screenshots/product-detail.png" width="100%">
\</p>

---

## Beauty Journal

Editorial beauty content experience.

### Categories

- Skincare
- Haircare
- Wellness
- Bridal Beauty
- Luxury Beauty

\<p align="center">
&#x20; \<img src="./screenshots/journal.png" width="100%">
\</p>

---

## User Dashboard

Personalized user experience.

### Features

- Beauty Profile Management
- Address Management
- Order Tracking
- Appointment Tracking
- Profile Image Upload
- Session History

\<p align="center">
&#x20; \<img src="./screenshots/profile.png" width="100%">
\</p>

---

## Admin Dashboard

Complete administrative management system.

### User Management

- View Users
- Delete Users

### Product Management

- Create Products
- Update Products
- Delete Products
- Restore Products

### Journal Management

- Create Journals
- Edit Journals
- Delete Journals

### Salon Management

- Manage Salons
- Approve Salons
- Update Salons

### Order Management

- Update Order Status
- Monitor Orders

\<p align="center">
&#x20; \<img src="./screenshots/admin-dashboard.png" width="100%">
\</p>

---

# System Architecture

```text
┌────────────────────────────────────┐
│             Frontend               │
│ React 19 + TypeScript              │
│ TanStack Start + Vite              │
│ Tailwind CSS                       │
└──────────────────┬─────────────────┘
                   │
                   │ REST API
                   ▼
┌────────────────────────────────────┐
│          Backend API               │
│       Node.js + Express.js          │
│          TypeScript                │
└──────────────────┬─────────────────┘
                   │
        ┌──────────┼───────────┐
        ▼          ▼           ▼
   PostgreSQL   Cloudinary    Groq API
     Neon        Media       AI Models
        │
        ▼
   Prisma ORM
        │
        ▼
   Database Operations
```

---

# Tech Stack

## Frontend

- React 19
- TypeScript
- TanStack Start
- TanStack Router
- Vite
- Tailwind CSS
- Shadcn UI
- Radix UI
- Lucide React

## Backend

- Node.js
- Express.js
- TypeScript
- REST API

## Database

- PostgreSQL
- Neon PostgreSQL

## ORM

- Prisma ORM

## Authentication

- JWT
- HTTP-only Cookies
- bcryptjs

## AI

- Groq API
- OpenAI GPT-OSS 120B (`openai/gpt-oss-120b`)
- Groq Chat Completions API
- Context-aware conversational AI
- Beauty profile integration
- Role-based system prompts

## Media Storage

- Cloudinary

## Deployment

- Vercel (Frontend)
- Render (Backend)
- Neon PostgreSQL (Database)
- Cloudinary (Media Storage)

---

# Database Models

The platform uses Prisma ORM with PostgreSQL for persistent data management.

## User

```text
id
name
email
passwordHash
phone
profileImage
createdAt
updatedAt
```

## BeautyProfile

```text
id
userId
skinType
hairType
concerns
preferences
```

## Conversation

```text
id
userId
title
createdAt
```

## Message

```text
id
conversationId
role
content
createdAt
```

## Address

```text
id
userId
city
state
country
```

## Appointment

```text
id
userId
salonId
date
status
```

## Order

```text
id
userId
total
status
createdAt
```

---

# API Endpoints

The backend exposes REST API endpoints for authentication, AI conversations, user management, marketplace operations, appointments, and administration.

## Authentication

```http
POST /auth/signup
POST /auth/login
POST /auth/logout

GET /auth/me
PATCH /auth/me

POST /auth/profile-image
```

## AI

```http
GET /ai/sessions
POST /ai/sessions

GET /ai/sessions/:id
PUT /ai/sessions/:id
DELETE /ai/sessions/:id

POST /ai/chat

GET /ai/profile
POST /ai/profile
```

## Orders

```http
GET /orders
POST /orders
GET /orders/:id
```

## Appointments

```http
GET /appointments
POST /appointments
PUT /appointments/:id
```

## Admin

```http
GET /admin/users
GET /admin/orders
GET /admin/products
GET /admin/journals
GET /admin/salons
```

---

# Environment Variables

Environment variables must be configured separately for the frontend and backend.

## Frontend

```env
VITE_API_URL=
```

Set `VITE_API_URL` to the backend API base URL.

For the deployed application:

```env
VITE_API_URL=https://aura-backend-rbpm.onrender.com
```

## Backend

```env
DATABASE_URL=
JWT_SECRET=
GROQ_API_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CORS_ORIGIN=
```

`CORS_ORIGIN` should contain the frontend origin permitted to access the backend.

Production frontend:

```env
CORS_ORIGIN=https://aura-pearl-six.vercel.app
```

**Note:** Never commit actual API keys, database credentials, or JWT secrets to the repository.

---

# Local Installation

## 1. Clone the Repository

```bash
git clone https://github.com/tejashree2405/aura.git
cd aura
```

## 2. Setup Frontend

Navigate to the frontend directory:

```bash
cd aura-luxury-finds
```

Install dependencies:

```bash
npm install
```

Create a `.env` file and configure the backend API URL:

```env
VITE_API_URL=http://localhost:3004
```

Start the frontend development server:

```bash
npm run dev
```

## 3. Setup Backend

Open a separate terminal and navigate to the backend directory:

```bash
cd aura/backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file containing the required backend environment variables.

Generate the Prisma client:

```bash
npx prisma generate
```

Run database migrations:

```bash
npx prisma migrate deploy
```

Start the backend development server:

```bash
npm run dev
```

The frontend and backend can now run independently in their respective terminals.

---

# Deployment

### Frontend — Vercel

The frontend is deployed on Vercel with production builds connected to the GitHub repository.

Live URL:

[https://aura-pearl-six.vercel.app/](https://aura-pearl-six.vercel.app/)

### Backend — Render

The Node.js and Express backend is deployed on Render.

API URL:

[https://aura-backend-rbpm.onrender.com](https://aura-backend-rbpm.onrender.com)

Health Check:

[https://aura-backend-rbpm.onrender.com/health](https://aura-backend-rbpm.onrender.com/health)

### Database — Neon

PostgreSQL database hosted on Neon and accessed through Prisma ORM.

### Media Storage — Cloudinary

Cloudinary handles image and media storage for the application.

### AI Infrastructure — Groq

The AI concierge uses Groq's API for conversational AI inference.

---

# Future Enhancements

- AI Skin Analysis
- Product Recommendation Engine
- Vector Search & RAG
- Real-time Appointment Availability
- Payment Gateway Integration
- Mobile Application
- Salon Analytics Dashboard
- Recommendation Analytics

---

# Project Highlights

- Full-Stack Application
- AI Integration with Groq
- Conversational AI Assistant
- Context-Aware Recommendations
- Role-Based AI Assistance
- JWT Authentication
- Cloud Storage Integration
- PostgreSQL Database Persistence
- Prisma ORM
- Persistent Conversation Management
- Admin Dashboard
- REST API Architecture
- Modern UI/UX
- Responsive Design
- Production Deployment

---

# Author

**Tejashree Venkatesh**

GitHub: [https://github.com/tejashree2405](https://github.com/tejashree2405)

LinkedIn: [https://www.linkedin.com/in/tejashree-v/](https://www.linkedin.com/in/tejashree-v/)

Live Application: [https://aura-pearl-six.vercel.app/](https://aura-pearl-six.vercel.app/)
