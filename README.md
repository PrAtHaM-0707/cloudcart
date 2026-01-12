# CloudCart

A full-stack e-commerce application built with modern web technologies. CloudCart allows users to browse, create, edit, and comment on products in a seamless online shopping experience.

## Features

- **User Authentication**: Secure authentication using Clerk
- **Product Management**: Create, read, update, and delete products
- **Comments System**: Users can comment on products
- **Responsive Design**: Modern UI built with React and Tailwind CSS
- **Real-time Data**: Efficient data fetching with React Query
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations

## Tech Stack

### Backend
- **Runtime**: Node.js (>=20.0.0)
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM
- **Authentication**: Clerk Express

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS + DaisyUI
- **Routing**: React Router
- **State Management**: React Query
- **HTTP Client**: Axios
- **Icons**: Lucide React
- **Linting**: ESLint

## Project Structure

```
CloudCart/
├── backend/                 # Express.js API server
│   ├── src/
│   │   ├── config/          # Environment configuration
│   │   ├── controllers/     # Route handlers
│   │   ├── db/              # Database schema and queries
│   │   ├── routes/          # API routes
│   │   └── index.ts         # Server entry point
│   ├── drizzle.config.ts    # Drizzle configuration
│   ├── package.json
│   └── tsconfig.json
├── frontend/                # React application
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── hooks/           # Custom React hooks
│   │   ├── lib/             # Utility functions and API clients
│   │   ├── pages/           # Page components
│   │   └── App.jsx          # Main app component
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── package.json             # Root package.json for orchestration
└── README.md
```

## Prerequisites

- Node.js >= 20.0.0
- PostgreSQL database
- Clerk account for authentication

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/PrAtHaM-0707/cloudcart.git
   cd CloudCart
   ```

2. **Install dependencies**
   ```bash
   npm run build
   ```
   This command installs dependencies for both backend and frontend.

3. **Environment Setup**

   Create `.env` files in both `backend/` and `frontend/` directories.

   **Backend (.env)**
   ```env
   DATABASE_URL=postgresql://username:password@localhost:5432/cloudcart
   CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   FRONTEND_URL=http://localhost:5173
   ```

   **Frontend (.env)**
   ```env
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   VITE_API_URL=http://localhost:3000/api
   ```

4. **Database Setup**
   ```bash
   cd backend
   npm run db:push
   ```
   This pushes the database schema to your PostgreSQL instance.

## Usage

### Development

1. **Start the backend server**
   ```bash
   cd backend
   npm run dev
   ```
   The API server will start on `http://localhost:3000`

2. **Start the frontend development server**
   ```bash
   cd frontend
   npm run dev
   ```
   The React app will start on `http://localhost:5173`

### Production

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start the production server**
   ```bash
   npm start
   ```

## API Endpoints

- `GET /api/health` - Health check
- `GET /api/users` - User management
- `GET /api/products` - Product management
- `GET /api/comments` - Comments management

## Scripts

### Root Scripts
- `npm run build` - Install dependencies and build both frontend and backend
- `npm start` - Push database schema and start the backend server

### Backend Scripts
- `npm run dev` - Start development server with hot reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm run start` - Start production server
- `npm run db:push` - Push database schema changes

### Frontend Scripts
- `npm run dev` - Start Vite development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
