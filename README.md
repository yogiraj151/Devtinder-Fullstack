# DevTinder — Full-Stack Developer Networking Platform

DevTinder is a developer networking application that helps developers discover other developers, send and manage connection requests, view profiles, and communicate through real-time chat. It also includes AI-assisted profile and chat functionality.

This repository contains both the React frontend and the Node.js/Express backend.

## Repository structure

```text
DevTinder/
├── backend/       # Node.js, Express, MongoDB, Socket.IO and API
├── frontend/      # React, Vite, Redux Toolkit and Socket.IO client
└── README.md
```

## Main features

- User registration, login and logout
- Developer profile creation and editing
- Developer discovery feed
- Connection requests and connection management
- Real-time chat and notifications using Socket.IO
- Gemini-powered AI assistant and profile bio enhancement
- GitHub profile/repository integration
- Cloudinary profile image uploads
- Scheduled email notifications

## Technology stack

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

## Setup and execution

Open two terminals from the repository root.

### 1. Configure and start the backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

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

### 2. Configure and start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

The frontend's API base URL is currently selected in `frontend/src/utils/constants.js`: it uses `http://localhost:3000` on localhost and the configured deployed API URL for non-local hosts.

## Build and lint the frontend

```bash
cd frontend
npm run build
npm run lint
```

## API documentation

See [`backend/api_list.md`](backend/api_list.md) for the available API endpoints.

## Architecture overview

The application is organized as a frontend client and a modular backend:

1. The React frontend renders pages and components and manages client-side state with Redux Toolkit.
2. The frontend calls the Express REST API using Axios and sends cookies with credentialed requests.
3. The backend validates requests, applies authentication middleware, and executes domain logic through routers and Mongoose models.
4. MongoDB stores users, connection requests, chats, messages and notifications.
5. Socket.IO provides authenticated real-time communication and notification events.
6. External integrations provide AI assistance, GitHub data, image hosting and email delivery.

## Testing and known limitations

- The frontend provides `npm run build` and `npm run lint` scripts.
- The backend package currently does not define an automated test script. Test API flows manually or add automated tests before relying on this project in production.
- External features require valid credentials and network access.
- Real-time chat requires the backend and frontend to be running and the user to be authenticated.
- Review deployment URLs, CORS settings, environment variables and database network access before deploying.
- This repository is a combined source-code submission; the merge itself does not imply that all integrations or deployment environments have been tested.

## Screenshots and demonstration

Add screenshots or a short demo recording to a `screenshots/` or `demo/` directory and link them here before submission.

## Code0 development-tool usage

The assessment requires documenting 3–5 genuine development activities completed with the Code0 VS Code extension. Fill in this section after performing the work; do not claim unperformed actions.

For each activity, record:
1. The task and relevant files.
2. What Code0 suggested or helped investigate.
3. What you independently checked (commands, API requests, browser behaviour, logs, or code review).
4. The final change and observed outcome.

Suggested activities to document after completing and verifying them:
- MongoDB connection/configuration troubleshooting.
- JWT authentication and protected-route review.
- Connection-request state transitions.
- Socket.IO chat and notification flow.
- Gemini AI integration.

## Security

- Do not commit `.env`, API keys, database credentials, JWT secrets, email passwords or private tokens.
- Use a least-privilege MongoDB database user.
- Rotate any credential that has accidentally been committed or shared.
