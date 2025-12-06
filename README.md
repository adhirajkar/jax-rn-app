# JAX - Twitter/X Clone

A full-stack Twitter/X clone built with React Native and Express.js, featuring real-time social media functionality with posts, comments, notifications, and user interactions.

## Screenshots

<p align="center">
  <img src="./screenshots/ss1.png" width="300" alt="Screenshot 1" />
  <img src="./screenshots/ss2.png" width="300" alt="Screenshot 2" />
</p>

## Tech Stack

### Mobile App
- **React Native** (0.79.4) with **Expo** (~53.0.12)
- **Expo Router** for file-based navigation
- **NativeWind** for styling (Tailwind CSS for React Native)
- **TanStack Query** for data fetching and caching
- **Clerk** for authentication
- **TypeScript** for type safety

### Backend
- **Node.js** with **Express.js** (5.1.0)
- **MongoDB** with **Mongoose** for database
- **Clerk** for authentication
- **Cloudinary** for image uploads
- **Multer** for file handling

## Features

- User authentication and authorization (Clerk)
- Create, read, update, and delete posts
- Like and comment on posts
- Real-time notifications
- User profiles with avatars
- Image uploads and media handling
- Follow/unfollow users
- Responsive mobile UI

## Project Structure

```
x-clone-rn/
├── backend/          # Express.js REST API
│   ├── src/
│   │   ├── config/      # Database and environment configuration
│   │   ├── controllers/ # Request handlers
│   │   ├── middleware/  # Custom middleware
│   │   ├── models/      # Mongoose schemas
│   │   ├── routes/      # API routes
│   │   └── server.js    # Entry point
│   └── package.json
│
├── mobile/           # React Native + Expo app
│   ├── app/            # File-based routing (Expo Router)
│   ├── components/     # Reusable UI components
│   ├── hooks/          # Custom React hooks
│   ├── utils/          # Utility functions
│   ├── types/          # TypeScript type definitions
│   └── package.json
│
└── screenshots/      # App screenshots
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- MongoDB instance (local or cloud)
- Clerk account for authentication
- Cloudinary account for image uploads

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the backend directory with the following variables:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   NODE_ENV=development
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

   The server will run on `http://localhost:5000` with auto-reload on file changes.

### Mobile App Setup

1. Navigate to the mobile directory:
   ```bash
   cd mobile
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the mobile directory:
   ```env
   EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   EXPO_PUBLIC_API_URL=http://localhost:5000/api
   ```

4. Start the Expo development server:
   ```bash
   npm start
   ```

5. Run on your preferred platform:
   ```bash
   # iOS
   npm run ios

   # Android
   npm run android

   # Web
   npm run web
   ```

## API Endpoints

### Users
- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user profile
- `POST /api/users/:id/follow` - Follow/unfollow user

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create new post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post
- `POST /api/posts/:id/like` - Like/unlike post

### Comments
- `GET /api/comments/:postId` - Get comments for a post
- `POST /api/comments` - Create comment
- `DELETE /api/comments/:id` - Delete comment

### Notifications
- `GET /api/notifications` - Get user notifications
- `PUT /api/notifications/:id/read` - Mark notification as read

## Development Scripts

### Backend
- `npm run dev` - Start development server with auto-reload
- `npm start` - Start production server

### Mobile
- `npm start` - Start Expo development server
- `npm run android` - Run on Android
- `npm run ios` - Run on iOS
- `npm run web` - Run on web
- `npm run lint` - Run ESLint

## Deployment

### Backend
The backend is configured for deployment on Vercel (see `vercel.json`). You can also deploy to any Node.js hosting platform.

### Mobile
Build and deploy the mobile app using Expo's build service:
```bash
cd mobile
eas build --platform ios
eas build --platform android
```

## License

This project is licensed under the ISC License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
