# Findbase — Pan-India Lost & Found AI Matching Platform

**A full-stack Lost & Found platform designed to help people report, discover, and recover lost belongings through a centralized digital system.**

Findbase is an individual project developed for **INT257 – Modern Web Application Development** at Lovely Professional University. The platform aims to bring lost-item and found-item reports together in one place and help users identify potentially matching belongings using item descriptions, categories, locations, dates, images, and AI-assisted similarity analysis.

Instead of depending entirely on scattered social media posts, notice boards, or informal communication, Findbase provides a structured platform for reporting and managing lost and found items.

## Project Links

- **Live Application:** https://pan-india-lost-and-found.vercel.app/
- **GitHub Repository:** https://github.com/anurag-k-jha/pan-india-lost-and-found
- **Project Video:** https://lnkd.in/p/gk2JFvT3

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Problem Statement](#problem-statement)
3. [Objectives](#objectives)
4. [Key Features](#key-features)
5. [Technology Stack](#technology-stack)
6. [Project Structure](#project-structure)
7. [System Architecture](#system-architecture)
8. [Database Design](#database-design)
9. [API Reference](#api-reference)
10. [Authentication and Security](#authentication-and-security)
11. [AI Matching Engine](#ai-matching-engine)
12. [Application Workflows](#application-workflows)
13. [Installation and Setup](#installation-and-setup)
14. [Environment Variables](#environment-variables)
15. [Testing and Deployment](#testing-and-deployment)
16. [Challenges and Solutions](#challenges-and-solutions)
17. [Future Enhancements](#future-enhancements)
18. [Conclusion](#conclusion)

---

## 1. Project Overview

Findbase is a web-based lost-and-found management system built using Next.js, React, JavaScript, and MySQL.

The application is designed to connect people who have lost belongings with people who have found them. Users can create accounts, report lost or found items, provide item descriptions, specify locations and dates, and manage their reports through a dashboard.

The project also includes an AI-assisted matching approach intended to identify potentially related lost and found reports. Additional modules provide a structured approach to claims, verification, communication, and administrative management.

The long-term goal is to make the platform useful beyond a single college campus by supporting a wider community across India.

## 2. Problem Statement

People frequently lose personal belongings such as mobile phones, wallets, bags, keys, identity cards, and other valuable items.

Finding these belongings can be difficult because information is usually distributed across different communication channels. A person who finds an item may not know how to contact its owner, while someone who loses an item may never see the relevant found-item announcement.

The absence of a centralized reporting and matching system creates several problems:

- Lost and found reports are scattered across different platforms.
- Users may not discover relevant reports.
- Manually comparing item descriptions is time-consuming.
- There is no consistent process for submitting and managing claims.
- Verifying ownership can be difficult.
- Tracking the return of recovered belongings can lack transparency.

**Proposed Solution:** Findbase provides a centralized platform where users can report lost and found belongings and identify potentially matching records through a structured search and matching system.

## 3. Objectives

The primary objectives are:

1. Develop a responsive web application using Next.js.
2. Provide user registration and login functionality.
3. Allow users to report lost and found belongings.
4. Store and retrieve item information using a MySQL database.
5. Provide a dashboard for managing submitted reports.
6. Develop an AI-assisted matching mechanism for comparing lost and found reports.
7. Provide a structured claim and ownership-verification workflow.
8. Support administrative management of reported items.
9. Maintain source code using Git and GitHub.
10. Deploy the application so that it can be accessed online.

## 4. Key Features

The repository contains modules designed around the following functionality. Availability of each feature in the live deployment should be confirmed through testing.

### User Management
- User registration and login.
- Password hashing.
- User authentication using JSON Web Tokens.
- User profile and account management.

### Lost and Found Reporting
- Submit lost-item reports.
- Submit found-item reports.
- Add item names, descriptions, categories, locations, and dates.
- Associate image URLs with item records when image uploading is configured.
- View and manage item records.

### AI-Assisted Matching
- Compare lost and found item information.
- Consider item names, descriptions, categories, dates, and locations.
- Generate similarity scores and explanations when the AI service is configured.
- Provide a rule-based matching fallback where implemented.

### Claims and Verification
- Submit a claim for a potentially matching item.
- Support ownership-verification questions.
- Track claim status.
- Provide a structured process for resolving disputes.

### Communication and Notifications
- Chat-related API and interface modules.
- Message storage and retrieval.
- Notification-related API functionality.

### Administrative Management
- Admin dashboard and user management modules.
- Item check-in and registry functionality.
- Physical handover and delivery-record modules.
- Report and locked-claim management modules.

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 |
| Frontend | React 19 |
| Programming Language | JavaScript (ES Modules) |
| Routing | Next.js App Router |
| Database | MySQL 8 |
| Database Driver | mysql2/promise |
| Authentication | JSON Web Token (JWT) |
| Password Hashing | bcrypt |
| Styling | Tailwind CSS v4 and CSS |
| Image Storage | Cloudinary integration |
| AI Integration | Google Gemini API |
| Version Control | Git and GitHub |
| Deployment | Vercel |

External services such as Cloudinary and Google Gemini require valid credentials and successful configuration before their corresponding features can be used.

## 6. Project Structure

The project follows the Next.js App Router structure.

```text
lost-and-found/
│
├── app/
│   ├── admin/
│   │   ├── page.js
│   │   ├── users/
│   │   ├── management/
│   │   └── registry/
│   │
│   ├── api/
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── logout/
│   │   │
│   │   ├── items/
│   │   ├── matches/
│   │   ├── claims/
│   │   ├── chats/
│   │   ├── verification/
│   │   ├── notifications/
│   │   ├── upload/
│   │   ├── health/
│   │   ├── cleanup/
│   │   ├── user/
│   │   └── admin/
│   │
│   ├── chat/
│   ├── claims/
│   ├── dashboard/
│   ├── items/
│   │   ├── lost/
│   │   └── found/
│   ├── notifications/
│   ├── profile/
│   ├── login/
│   ├── register/
│   ├── layout.js
│   ├── page.js
│   └── globals.css
│
├── components/
│   ├── Navbar.js
│   ├── AdminNavbar.js
│   └── ProtectedRoute.js
│
├── context/
│   └── AuthContext.js
│
├── lib/
│   ├── auth.js
│   ├── db.js
│   ├── cloudinary.js
│   └── gemini.js
│
├── middleware.js
├── next.config.mjs
├── vercel.json
├── package.json
└── README.md
```

*The structure above describes the repository's documented modules. Refer to the actual repository for the complete current file list.*

## 7. System Architecture

Findbase follows a full-stack web application architecture.

```text
             USER / BROWSER
                    |
                    | HTTPS
                    v
          NEXT.JS 16 APPLICATION
                    |
          ----------------------
          |                    |
          v                    v
     REACT UI              API ROUTES
          |                    |
          |              AUTHENTICATION
          |                    |
          |              BUSINESS LOGIC
          |                    |
          |          --------------------
          |          |         |        |
          |          v         v        v
          |        MYSQL   GEMINI   CLOUDINARY
          |          |       AI       IMAGES
          |          |
          -----------|
                    |
                    v
             APPLICATION RESPONSE
```

### Main Components

**Frontend:** React components and Next.js pages provide the user interface.

**Backend:** Next.js API route handlers process authentication, item reporting, database operations, and other application requests.

**Database:** MySQL stores user accounts, item reports, matching records, claims, and other application data.

**AI Service:** Google Gemini integration is intended to assist with identifying similarities between lost and found reports.

**Image Storage:** Cloudinary integration is intended to store uploaded item images and provide image URLs.

**Deployment:** Vercel provides the hosting environment for the Next.js application.

## 8. Database Design

The project uses MySQL for persistent data storage.

The documented database design contains the following tables:

| Table | Purpose |
|---|---|
| `users` | Stores user account information and roles. |
| `items` | Stores lost and found item reports. |
| `matches` | Stores potential matches between lost and found items. |
| `claims` | Stores ownership claim information. |
| `verification_questions` | Stores claim-verification questions and answer hashes. |
| `chats` | Stores conversations associated with claims. |
| `messages` | Stores messages exchanged between users. |
| `notifications` | Stores user notifications. |
| `handin_confirmations` | Stores physical item hand-in confirmations. |
| `delivery_records` | Stores item delivery and handover information. |
| `admin_reports` | Stores user-submitted reports and administrative notes. |

### Database Relationships

```text
users
  |
  +------ items
  |         |
  |         +------ matches
  |                  |
  |                  +------ claims
  |                           |
  |                           +------ verification_questions
  |                           |
  |                           +------ chats
  |                           |        |
  |                           |        +------ messages
  |                           |
  |                           +------ handin_confirmations
  |                           |
  |                           +------ delivery_records
  |
  +------ notifications
  |
  +------ admin_reports
```

The database design uses unique identifiers to connect related records and support structured data retrieval.

## 9. API Reference

The application contains Next.js API route handlers for different operations.

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user. |
| POST | `/api/auth/login` | Authenticate a user. |
| POST | `/api/auth/logout` | Handle logout. |

### Items

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/items` | Retrieve item records. |
| POST | `/api/items` | Create an item report. |
| GET | `/api/items/[id]` | Retrieve an individual item. |
| PATCH | `/api/items/[id]` | Update an item. |
| DELETE | `/api/items/[id]` | Delete an item. |

### Matching

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/matches` | Initiate item matching. |
| GET | `/api/matches` | Retrieve matching records. |
| GET | `/api/matches/[id]` | Retrieve an individual match. |

### Claims and Verification

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/claims` | Create a claim. |
| GET | `/api/claims` | Retrieve claims. |
| PATCH | `/api/claims/[id]` | Update claim status. |
| POST | `/api/verification` | Set a verification question. |
| GET | `/api/verification/[claimId]` | Retrieve verification status. |
| POST | `/api/verification/[claimId]` | Submit a verification answer. |

### Chats and Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/chats` | Create or retrieve a chat. |
| GET | `/api/chats` | Retrieve chats. |
| GET | `/api/chats/[id]` | Retrieve chat information. |
| GET | `/api/chats/[id]/messages` | Retrieve messages. |
| POST | `/api/chats/[id]/messages` | Send a message. |
| GET | `/api/notifications` | Retrieve notifications. |
| PATCH | `/api/notifications` | Update notification status. |

### User and Administrative Operations

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/user/me` | Retrieve the current user's profile. |
| POST | `/api/user/change-password` | Change account password. |
| DELETE | `/api/user/delete` | Delete a user account. |
| POST | `/api/upload` | Handle image uploads. |
| GET | `/api/health` | Check application/database health. |
| GET | `/api/admin/items` | Retrieve administrative item records. |
| GET | `/api/admin/users` | Retrieve user records for administration. |
| GET | `/api/admin/registry` | Retrieve registry information. |
| GET | `/api/admin/reports` | Retrieve administrative reports. |

*This is a summary of the documented routes, not a guarantee that every endpoint has been tested or is enabled in the deployed environment.*

## 10. Authentication and Security

The project includes an authentication system based on JSON Web Tokens and bcrypt.

### JWT Authentication
- JWT is used for user authentication.
- Tokens are signed using a secret environment variable.
- Authenticated requests carry a token.
- Protected application routes and API handlers check authentication.

### Password Protection
- bcrypt is used to hash user passwords before database storage.
- Passwords should never be stored in plain text.

### Role-Based Access
The documented user roles are:

- `user` — standard application access.
- `admin` — administrative access.

### Other Security Considerations
- Protect private routes and user-specific operations.
- Validate incoming API data.
- Check resource ownership before allowing updates or deletion.
- Keep database credentials and third-party API keys on the server.
- Use HTTPS for deployed application traffic.
- Avoid committing `.env.local` or other secret files to GitHub.

## 11. AI Matching Engine

The project includes a Gemini integration in `lib/gemini.js` intended to compare lost and found item reports.

The matching approach considers information such as:

- Item name and description.
- Item category.
- Reported location.
- Date of loss or discovery.
- Image information, where supported by the implementation.

The documented design also includes a rule-based fallback matcher for cases where the Gemini service cannot be used.

### Intended Matching Process

```text
USER SUBMITS ITEM REPORT
          |
          v
RETRIEVE OPPOSITE-TYPE ITEMS
          |
          v
COMPARE ITEM INFORMATION
          |
          v
AI-ASSISTED MATCHING
          |
          v
CALCULATE SIMILARITY
          |
          v
DISPLAY POTENTIAL MATCHES
```

The actual AI matching result depends on valid Gemini credentials, available API quota, and successful integration testing. The matching feature should only be described as operational after a successful end-to-end test.

## 12. Application Workflows

### Workflow 1: User Registration and Login

1. A user opens the application.
2. The user creates an account.
3. Account information is submitted to the backend.
4. The password is hashed before storage.
5. The user logs in with registered credentials.
6. The application provides access to authenticated pages.

### Workflow 2: Reporting a Lost Item

1. The user logs in.
2. The user opens the lost-item reporting section.
3. The user enters item details.
4. The report is submitted.
5. The application stores the report in MySQL.
6. The user can view the submitted report through the application.

### Workflow 3: Reporting a Found Item

1. A user opens the found-item reporting section.
2. The user enters details about the discovered item.
3. The report is submitted to the backend.
4. The application stores the found-item information.
5. The report can be considered during matching.

### Workflow 4: Potential Match and Claim

1. The system identifies potentially related lost and found reports.
2. A user reviews a potential match.
3. The user can initiate the documented claim workflow.
4. Ownership verification can be performed through the verification module.
5. The claim can progress through its defined statuses.

### Workflow 5: Administrative Handover

The documented administrative modules provide a workflow for recording items received by an office and tracking their eventual delivery to the rightful recipient.

## 13. Installation and Setup

### Prerequisites

Install the following software:

- Node.js (compatible with the project's Next.js version).
- npm.
- Git.
- MySQL Server 8.
- MySQL Workbench (recommended).
- Visual Studio Code.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/pan-india-lost-and-found.git
```

### Step 2: Open the Project

```bash
cd pan-india-lost-and-found
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure MySQL

1. Start the MySQL server.
2. Open MySQL Workbench.
3. Create a database named `loss_and_found`.
4. Import or execute the project's database schema.
5. Configure the database connection string in `.env.local`.

### Step 5: Configure Environment Variables

Create a `.env.local` file in the project's root directory and add the required values.

See the [Environment Variables](#14-environment-variables) section.

### Step 6: Start the Development Server

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

### Step 7: Create a Production Build

```bash
npm run build
```

Run this command to check whether the project can be built for production.

## 14. Environment Variables

Create a `.env.local` file in the project root.

```env
# MySQL Database
DATABASE_URL=mysql://username:password@localhost:3306/loss_and_found

# Authentication
JWT_SECRET=your_secure_random_secret

# Cloudinary Image Storage
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# Cleanup Endpoint Protection
CLEANUP_SECRET=your_secure_cleanup_secret
```

**Important:**
- Replace example values with your own credentials.
- Never publish real credentials in GitHub, screenshots, reports, or videos.
- Configure production environment variables separately in Vercel.
- Only configure external services that are actually used by the application.

## 15. Testing and Deployment

### Testing

The application should be tested through the following scenarios:

| Test Case | Expected Result |
|---|---|
| Open homepage | Landing page loads. |
| Register a new user | Account is created successfully. |
| Login with valid details | User can access authenticated pages. |
| Login with invalid details | Application displays an appropriate error. |
| Submit a lost-item report | Report is stored in the database. |
| Submit a found-item report | Report is stored in the database. |
| Retrieve item records | Relevant item records are displayed. |
| Upload an image | Image is uploaded when Cloudinary is configured. |
| Run matching | Matching results are returned when the service is configured. |
| Open protected pages | Unauthenticated users are restricted. |

Record the actual test results before submitting the project.

### GitHub Version Control

GitHub is used to maintain the source code and project history.

Typical commands:

```bash
git status
git add .
git commit -m "Update Findbase project"
git push origin main
```

Ensure that `.env.local`, passwords, API keys, and other private configuration files are excluded from version control.

### Vercel Deployment

The project is designed for deployment on Vercel.

General deployment process:

1. Push the source code to GitHub.
2. Import the repository into Vercel.
3. Configure the required production environment variables.
4. Connect a hosted MySQL database accessible from the deployed application.
5. Deploy the Next.js application.
6. Test registration, login, database operations, and other enabled features using the live URL.

**Important:** A local MySQL database running on a personal laptop is not automatically accessible to a Vercel deployment. Production deployment requires an appropriately hosted database.

## 16. Challenges and Solutions

### Challenge 1: Managing User Authentication

**Challenge:** The application needs to distinguish authenticated users from visitors and protect user-specific information.

**Approach:** JWT-based authentication and bcrypt password hashing are included in the project architecture.

### Challenge 2: Managing Structured Data

**Challenge:** Lost and found reports, users, claims, and messages require structured storage and retrieval.

**Approach:** MySQL is used as the relational database, with separate tables for the main application entities.

### Challenge 3: Identifying Similar Items

**Challenge:** Two reports describing the same belonging may use different words or incomplete information.

**Approach:** The project includes an AI-assisted matching design and a rule-based fallback approach.

### Challenge 4: Handling Images

**Challenge:** Images can help users recognize belongings, but storing image files directly in a relational database is not ideal.

**Approach:** The project includes Cloudinary integration for external image storage.

### Challenge 5: Deployment Configuration

**Challenge:** A full-stack application requires its database and external services to be configured correctly in the production environment.

**Approach:** Environment variables are used to separate application configuration from source code, and Vercel is used as the deployment platform.

## 17. Future Enhancements

Possible future improvements include:

1. Improve AI matching accuracy using image similarity and additional item attributes.
2. Add location-based search and map integration.
3. Add email and push notifications.
4. Improve mobile responsiveness.
5. Add stronger identity and ownership verification.
6. Introduce multilingual support for users across India.
7. Add analytics for lost and recovered items.
8. Improve moderation and fraud-prevention mechanisms.
9. Add a more scalable notification and rate-limiting system.
10. Improve accessibility and application performance.

## 18. Conclusion

Findbase proposes a centralized digital solution to the common problem of lost and found belongings.

The project combines Next.js, React, JavaScript, MySQL, authentication, and external service integrations to create a structured platform for reporting and managing items.

Its broader objective is to make the process of discovering, claiming, verifying, and returning lost belongings more organized and accessible.

The project also provides practical experience in full-stack web development, database design, API development, authentication, version control, and application deployment.

---

## Project Information

| Detail | Information |
|---|---|
| Project Name | Findbase |
| Project Title | Pan-India Lost & Found AI Matching Platform |
| Course | INT257 – Modern Web Application Development |
| University | Lovely Professional University |
| Student | Anurag Kumar Jha |
| Registration Number | 25100652 |
| Framework | Next.js 16 |
| Database | MySQL |
| Language | JavaScript |
