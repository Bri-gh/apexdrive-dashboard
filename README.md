# ApexDrive Logistics Dashboard

A modern real-time logistics tracking dashboard built with React + Vite.

## Tech Stack
- React 18
- Vite
- Tailwind CSS
- Recharts
- Canvas API (live map)

## Features
- Live vehicle tracking map
- Driver management with search & filter
- Shipment table with pagination & CSV export
- Analytics with bar, line, area & pie charts
- Real-time notification system (fake WebSocket)
- Dark / Light theme toggle
- Collapsible sidebar
- Auth flow — login, forgot password, OTP, reset
- Live clock

## Getting Started

### 1. Install dependencies
npm install

### 2. Start the dev server
npm run dev

### 3. Open in browser
http://localhost:5173

## Login
Use any email and password on the login screen.
Click Sign In to enter the dashboard.

## Folder Structure
src/
├── components/   # Reusable UI components
├── pages/        # One file per page
├── data/         # Mock data and constants
├── theme.js      # Dark and light theme tokens
└── App.jsx       # Root app and routing