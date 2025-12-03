CampusThrift – A Campus Marketplace Platform

CampusThrift is a full-stack marketplace built for colleges and universities.
It enables students to buy, sell, rent, and share items, access the Night Market, and manage their listings—all through a simple, modern web interface.

This project includes a Next.js frontend and an Express.js + PostgreSQL backend, built with production-grade engineering practices, full authentication, image uploads, and containerization support.

Features
Marketplace

Post, edit, delete, and browse student listings

Image uploads (Cloudinary/local)

Advanced filters & search

QR-code for listings

🔄 Rent / Borrow System

Request to borrow items

Approve / reject requests

Track rental status

🍽 Night Market

Hostel-wise daily food/snack availability

Create and manage night-market posts

👤 Authentication & Users

Google OAuth login

Email/password login

JWT-based session management

Profile editing

🛡 Admin Panel

Manage users and listings

Moderate content

🔐 Security

Helmet

Rate limiting

CORS

Zod validation on all inputs

🧪 Testing

Jest test suite for backend services and controllers

🧱 Tech Stack
Frontend (Client)

Next.js 13/14 (App Router)

React + TypeScript

TailwindCSS

shadcn/ui (Radix UI components)

Axios / Fetch for API calls

Deployed on Vercel

Backend (Server)

Node.js + Express.js (TypeScript)

PostgreSQL

Prisma ORM

Passport.js (Google OAuth + Local)

Multer for file uploads

Cloudinary integration

qrcode library

DevOps

Dockerized frontend + backend

.dockerignore / .gitignore configured

Environment-based config (.env)
