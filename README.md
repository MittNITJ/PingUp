# PingUp – Social Media App

Modern social platform with real-time messaging, stories, group posts, voice/video calls, notifications, bookmarks, and more.

## Live Demo

- Live site: https://pingup-navy.vercel.app/

## Project Structure

```
PingUp-main/
├─ client/
│  ├─ eslint.config.js
│  ├─ index.html
│  ├─ package.json
│  ├─ public/
│  │  ├─ favicon.svg
│  │  └─ vite.svg
│  └─ src/
│     ├─ api/
│     │  └─ axios.js
│     ├─ app/
│     │  └─ store.js
│     ├─ assets/
│     │  ├─ assets.js
│     │  ├─ bgImage.png
│     │  ├─ favicon.svg
│     │  ├─ group_users.png
│     │  ├─ logo.svg
│     │  ├─ react.svg
│     │  ├─ sample_cover.jpg
│     │  ├─ sample_profile.jpg
│     │  └─ sponsored_img.png
│     ├─ components/  (UI & modals)
│     │  ├─ AddParticipantModal.jsx
│     │  ├─ Avatar.jsx
│     │  ├─ CallingScreen.jsx
│     │  ├─ CallInterface.jsx
│     │  ├─ CameraCapture.jsx
│     │  ├─ CreateGroupModal.jsx
│     │  ├─ GroupCard.jsx
│     │  ├─ GroupMembersList.jsx
│     │  ├─ GroupPostCard.jsx
│     │  ├─ GroupSettingsModal.jsx
│     │  ├─ IncomingCallModal.jsx
│     │  ├─ IncomingCallScreen.jsx
│     │  ├─ InlineCommentsSection.jsx
│     │  ├─ LikedBy.jsx
│     │  ├─ Loading.jsx
│     │  ├─ MenuItems.jsx
│     │  ├─ MobileBottomNav.jsx
│     │  ├─ Notification.jsx
│     │  ├─ NotificationBadge.jsx
│     │  ├─ NotificationPanel.jsx
│     │  ├─ PostCard.jsx
│     │  ├─ ProfileModal.jsx
│     │  ├─ ProfilePostsGrid.jsx
│     │  ├─ RecentMessages.jsx
│     │  ├─ ShareModal.jsx
│     │  ├─ ShareToStoryModal.jsx
│     │  ├─ Sidebar.jsx
│     │  ├─ StoriesBar.jsx
│     │  ├─ StoryModal.jsx
│     │  ├─ StoryViewer.jsx
│     │  ├─ SuggestedUserCard.jsx
│     │  ├─ UserCard.jsx
│     │  └─ UserProfileInfo.jsx
│     ├─ features/  (Redux slices)
│     │  ├─ bookmarks/
│     │  │  └─ bookmarksSlice.js
│     │  ├─ calls/
│     │  │  └─ callsSlice.js
│     │  ├─ comments/
│     │  │  └─ commentsSlice.js
│     │  ├─ connections/
│     │  │  └─ connectionsSlice.js
│     │  ├─ groups/
│     │  │  ├─ groupPostsSlice.js
│     │  │  └─ groupsSlice.js
│     │  ├─ messages/
│     │  │  └─ messagesSlice.js
│     │  ├─ notifications/
│     │  │  └─ notificationsSlice.js
│     │  └─ posts/
│     │     └─ postsSlice.js
│     ├─ pages/ (routed pages)
│     │  ├─ Bookmarks.jsx
│     │  ├─ CallHistory.jsx
│     │  ├─ ChatBox.jsx
│     │  ├─ Connections.jsx
│     │  ├─ CreatePost.jsx
│     │  ├─ Discover.jsx
│     │  ├─ Feed.jsx
│     │  ├─ GroupDetail.jsx
│     │  ├─ Groups.jsx
│     │  ├─ Layout.jsx
│     │  ├─ Login.jsx
│     │  ├─ Messages.jsx
│     │  ├─ Notifications.jsx
│     │  └─ Profile.jsx
│     ├─ services/
│     │  ├─ socketService.js
│     │  └─ webrtcService.js
│     ├─ App.jsx
│     ├─ index.css
│     └─ main.jsx
│
├─ server/
│  ├─ configs/
│  │  ├─ db.js
│  │  ├─ imageKit.js
│  │  ├─ multer.js
│  │  └─ nodeMailer.js
│  ├─ controllers/
│  │  ├─ bookmarkController.js
│  │  ├─ callController.js
│  │  ├─ commentController.js
│  │  ├─ groupController.js
│  │  ├─ groupMessageController.js
│  │  ├─ groupPostController.js
│  │  ├─ messageController.js
│  │  ├─ notificationController.js
│  │  ├─ postController.js
│  │  ├─ storyController.js
│  │  └─ userController.js
│  ├─ inngest/
│  │  └─ index.js
│  ├─ middlewares/
│  │  └─ auth.js
│  ├─ models/
│  │  ├─ Call.js
│  │  ├─ Comment.js
│  │  ├─ Connection.js
│  │  ├─ Group.js
│  │  ├─ GroupMessage.js
│  │  ├─ GroupPost.js
│  │  ├─ Message.js
│  │  ├─ Notification.js
│  │  ├─ Post.js
│  │  ├─ Story.js
│  │  └─ User.js
│  ├─ routes/
│  │  ├─ bookmarkRoutes.js
│  │  ├─ callRoutes.js
│  │  ├─ commentRoutes.js
│  │  ├─ groupRoutes.js
│  │  ├─ messageRoutes.js
│  │  ├─ notificationRoutes.js
│  │  ├─ postRoutes.js
│  │  ├─ storyRoutes.js
│  │  └─ userRotes.js
│  ├─ server.js
│  ├─ package.json
│  └─ vercel.json
└─ README.md
```

## Features

- Authentication and user profiles (via Clerk)
- Feed with posts, likes, comments, shares, and bookmarks
- Stories with viewer and share to story
- Direct messages and group messages
- Voice and video calling powered by WebRTC + sockets
- Groups with posts, members, and settings
- Real-time notifications

## Tech Stack

- Frontend: React, Vite, Redux Toolkit, Socket.IO client, WebRTC, Tailwind
- Backend: Node.js, Express, MongoDB/Mongoose, Socket.IO, Multer, ImageKit, Nodemailer
- Auth & Jobs: Clerk (auth), Inngest (background jobs)
- Infra: Vercel (deployment)

## Getting Started

Prerequisites

- Node.js 18+
- MongoDB connection string
- ImageKit credentials (if media uploads are enabled)
- SMTP credentials (for email features)
- Clerk API keys (auth)

Install dependencies

```bash
# from repository root
cd client && npm install
cd ../server && npm install
```

Environment variables
Create `.env` files as needed.

Server (`server/.env`):

```
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# Clerk (server)
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# ImageKit
IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_URL_ENDPOINT=your_url_endpoint

# SMTP / Email
SMTP_HOST=your_smtp_host
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_pass

# CORS
CLIENT_URL=http://localhost:5173
```

Client (`client/.env`):

```
VITE_API_URL=http://localhost:4000
# Clerk (client)
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

Run locally

```bash
# terminal 1 - backend
cd server
npm run server   # uses nodemon

# terminal 2 - frontend
cd client
npm run dev
```

Build (frontend)

```bash
cd client
npm run build
```

## Key Scripts

- Frontend (`client/package.json`): `dev`, `build`, `preview`, `lint`
- Backend (`server/package.json`): `server` (nodemon), `start` (node)

## API Overview (server)

Base URL (local): `http://localhost:4000`

- `GET /` – Health check ("Server is running")
- `POST /api/inngest/*` – Inngest events/serve
- `/:auth` – All routes protected via Clerk middleware
- ` /api/user/*` – User operations
- ` /api/post/*` – Post CRUD and interactions
- ` /api/story/*` – Stories
- ` /api/message/*` – Direct messaging

Additional route files exist for bookmarks, comments, calls, groups, notifications, etc., and may be mounted as features evolve.

## Frontend Architecture (client)

- State management via Redux Toolkit slices under `client/src/features`
- API calls centralized in `client/src/api/axios.js`
- Real-time: `client/src/services/socketService.js`
- Calling: `client/src/services/webrtcService.js`
- Pages under `client/src/pages` and shared UI in `client/src/components`

## Deployment

- Frontend is configured for Vercel via `client/vercel.json`
- Backend can be deployed to Node-friendly platforms; set environment variables accordingly
- Live site: https://pingup-navy.vercel.app/

## Contributing

1. Fork and branch from `main`
2. Create concise, atomic PRs
3. Follow existing code style and linting

## License

This project is provided as-is for learning and demonstration purposes.

## Credits

- By: MITT KUMAR SHARMA

