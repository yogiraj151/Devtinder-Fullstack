# DevTinder — Full-Stack Developer Networking Platform

DevTinder is a developer networking application that helps developers discover other developers, send and manage connection requests, view profiles, and communicate through real-time chat. It also includes AI-assisted profile and chat functionality.

This repository contains both the React frontend and the Node.js/Express backend.

## Repository Structure

```text
DevTinder/
├── backend/       # Node.js, Express, MongoDB, Socket.IO and API
├── frontend/      # React, Vite, Redux Toolkit and Socket.IO client
└── README.md
```

## Main Features

- User registration, login and logout
- Developer profile creation and editing
- Developer discovery feed
- Connection requests and connection management
- Real-time chat and notifications using Socket.IO
- Gemini-powered AI assistant and profile bio enhancement
- GitHub profile/repository integration
- Cloudinary profile image uploads
- Scheduled email notifications

## Technology Stack

**Frontend**
- React 19 and Vite
- React Router
- Redux Toolkit and React Redux
- Tailwind CSS and DaisyUI
- Axios
- Socket.IO Client
- Framer Motion and React Icons

**Backend**
- Node.js and Express 5
- MongoDB and Mongoose
- JWT and bcrypt
- Socket.IO
- Google Generative AI (Gemini)
- Cloudinary and Multer
- Nodemailer and node-cron

## Prerequisites

- Node.js and npm
- A MongoDB database (MongoDB Atlas or local MongoDB)
- API credentials for the integrations you intend to use (Gemini, Cloudinary, GitHub and email)

## Setup and Execution

Open two terminals from the repository root.

### 1. Configure and Start the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=3000
FRONTEND_URL=http://localhost:5173
DB_CONNECTION_SECRET=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret

GEMINI_API_KEY=your_gemini_api_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
GITHUB_TOKEN=your_github_token
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
```

Only configure the integrations you use, but provide the variables required by the corresponding feature. Never commit `.env` or real credentials.

Start the backend:

```bash
npm run dev
```

The backend runs on port `3000` by default.

### 2. Configure and Start the Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

The frontend's API base URL is currently selected in `frontend/src/utils/constants.js`: it uses `http://localhost:3000` on localhost and the configured deployed API URL for non-local hosts.

## Build and Lint the Frontend

```bash
cd frontend
npm run build
npm run lint
```

## API Documentation

See [`backend/api_list.md`](backend/api_list.md) for the available API endpoints.

## Architecture Overview

DevTinder follows a client-server architecture where the React frontend communicates with a modular Node.js/Express backend through REST APIs and Socket.IO.

### System Architecture Diagram

```mermaid
flowchart TB
    U["User / Browser"]

    subgraph FE["Frontend - React + Vite"]
        UI["React Components"]
        RR["React Router"]
        RTK["Redux Toolkit"]
        AX["Axios HTTP Client"]
        SC["Socket.IO Client"]
    end

    subgraph BE["Backend - Node.js + Express"]
        API["Express Server"]
        AUTH["JWT Authentication Middleware"]

        subgraph ROUTES["Backend API Routes"]
            AR["Authentication"]
            PR["Profile Management"]
            UR["User Discovery / Feed"]
            CR["Connection Requests"]
            CH["Chat"]
            NR["Notifications"]
            AIR["AI Assistant"]
        end

        SOS["Socket.IO Server"]

        subgraph MODELS["Mongoose Models"]
            UM["User Model"]
            CRM["Connection Request Model"]
            CM["Chat Model"]
            MM["Message Model"]
            NM["Notification Model"]
        end
    end

    DB[("MongoDB Atlas")]

    subgraph EXT["External Services"]
        GEM["Google Gemini API"]
        CL["Cloudinary"]
        GH["GitHub API"]
        EM["Nodemailer / Email Service"]
    end

    U --> UI
    UI --> RR
    UI <--> RTK
    UI --> AX
    UI --> SC

    AX -->|"HTTP / REST APIs"| API
    SC <-->|"Real-time events"| SOS

    API --> AUTH
    AUTH --> AR
    AUTH --> PR
    AUTH --> UR
    AUTH --> CR
    AUTH --> CH
    AUTH --> NR
    AUTH --> AIR

    AR --> UM
    PR --> UM
    UR --> UM
    CR --> CRM
    CH --> CM
    CH --> MM
    NR --> NM

    UM --> DB
    CRM --> DB
    CM --> DB
    MM --> DB
    NM --> DB
    SOS --> DB

    AIR --> GEM
    PR --> CL
    UR --> GH
    NR --> EM
```

### Architecture Components

1. **Frontend Layer:** React handles the user interface, React Router manages navigation, and Redux Toolkit manages application state.
2. **API Communication:** Axios communicates with the Express backend through REST APIs and sends credentialed requests.
3. **Authentication Layer:** JWT authentication middleware protects routes and verifies authenticated users.
4. **Backend Layer:** Express handles authentication, profile management, developer discovery, connection requests, chat, notifications and AI functionality.
5. **Database Layer:** MongoDB stores user profiles, connection requests, chats, messages and notifications using Mongoose models.
6. **Real-Time Layer:** Socket.IO enables real-time messaging and notification events between connected clients and the backend.
7. **External Integrations:** Gemini provides AI assistance, Cloudinary manages image uploads, GitHub provides developer information, and Nodemailer supports email delivery.

## Testing and Known Limitations

- The frontend provides `npm run build` and `npm run lint` scripts.
- The backend package currently does not define an automated test script. Test API flows manually or add automated tests before relying on this project in production.
- External features require valid credentials and network access.
- Real-time chat requires the backend and frontend to be running and the user to be authenticated.
- Review deployment URLs, CORS settings, environment variables and database network access before deploying.
- This repository is a combined source-code submission; the merge itself does not imply that all integrations or deployment environments have been tested.

## Screenshots and Demonstration

### Application Screenshots

**1. Landing Page**

![DevTinder Landing Page](screenshots/landing_page.png)

**2. Login Page**

![DevTinder Login](screenshots/login.png)

**3. Sign Up Page**

![DevTinder Signup](screenshots/signup.png)

**4. Developer Profile Setup**

![DevTinder User Profile](screenshots/user_profile.png)

**5. Developer Discovery Feed**

![DevTinder Feed](screenshots/Feed.png)

**6. Connections**

![DevTinder Connections](screenshots/Connection.png)

**7. Real-Time Chat**

![DevTinder Chat](screenshots/Chat.png)

### Demo Video

Watch the complete walkthrough of DevTinder, showcasing authentication, profile customization, developer discovery, connection management, and real-time chat.

[▶ Watch DevTinder Demo Video](demo/DevTinder%20Demo.mp4)

## Code0 Usage

- Used Code0 to investigate MongoDB connection configuration and identify potential database connectivity issues; verified the connection settings independently.
- Used Code0 to review JWT authentication and protected API routes; checked authentication and authorization logic in the backend.
- Used Code0 to analyze connection-request handling and state transitions; reviewed the corresponding API routes and database models.
- Used Code0 to investigate Socket.IO chat and notification functionality; examined event handling and real-time communication flow.
- Used Code0 to review Gemini AI integration; checked API configuration, request handling, and response generation.

## Security

- Do not commit `.env`, API keys, database credentials, JWT secrets, email passwords or private tokens.
- Use a least-privilege MongoDB database user.
- Rotate any credential that has accidentally been committed or shared.
