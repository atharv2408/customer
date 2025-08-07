# BidCab Driver App

A professional driver interface for the BidCab ride-hailing platform, built with React and Firebase.

## Features

### Authentication
- **Driver Login & Registration**: Secure authentication with email/password
- **Driver Profile Management**: Complete driver information including vehicle details and license
- **Firebase Integration**: User authentication and data storage

### Dashboard
- **Online/Offline Status**: Toggle availability with real-time location tracking
- **Location Services**: GPS-based location detection and continuous tracking
- **Interactive Map**: View current location with high accuracy positioning
- **Ride Request Management**: View and respond to incoming ride requests

### Ride Management
- **Bidding System**: Submit competitive bids for ride requests
- **Quick Accept**: Accept rides at suggested prices
- **Distance Calculation**: View distance to pickup locations
- **Ride Details**: Complete ride information including customer details

### Earnings & History
- **Earnings Dashboard**: Track daily, weekly, monthly, and total earnings
- **Ride History**: Complete history of completed rides with filters
- **Performance Stats**: Rating, completion rate, and ride statistics
- **Customer Feedback**: View ratings and feedback from customers

## Technology Stack

- **React 18+**: Modern React with hooks and functional components
- **React Router**: Navigation and routing
- **Firebase**: Authentication and Firestore database
- **Leaflet**: Interactive maps and location services
- **Axios**: HTTP client for API requests
- **i18next**: Internationalization support

## Installation

1. **Clone and setup**:
   ```bash
   cd cab-bidding-system-driver-new
   npm install
   ```

2. **Environment Setup**:
   - Copy `.env.example` to `.env`
   - Fill in your Firebase configuration values

3. **Firebase Setup**:
   - Create a Firebase project
   - Enable Authentication (Email/Password)
   - Create Firestore database
   - Add your configuration to `.env`

4. **Start Development Server**:
   ```bash
   npm start
   ```
   The app will run on http://localhost:3002

## Project Structure

```
src/
├── components/
│   ├── DriverLogin.js          # Driver authentication
│   └── PreciseLocationMap.js   # Location services and mapping
├── pages/
│   ├── DriverDashboard.js      # Main dashboard and ride management
│   └── DriverHistory.js        # Ride history and earnings
├── utils/
│   └── firebase.js             # Firebase configuration
├── App.js                      # Main app component
├── App.css                     # Styling
└── i18n.js                     # Internationalization
```

## Key Components

### DriverLogin
- Handles both login and registration
- Validates driver credentials
- Creates driver profiles in Firestore
- Manages authentication state

### DriverDashboard
- Real-time location tracking
- Online/offline status management
- Ride request display and bidding
- Live ride updates via Firestore

### DriverHistory
- Filterable ride history
- Earnings calculations and statistics
- Performance metrics
- Customer feedback display

### PreciseLocationMap
- High-accuracy GPS positioning
- Continuous location tracking
- Interactive map with custom markers
- Address reverse geocoding

## Firebase Collections

The app uses these Firestore collections:

- `drivers`: Driver profiles and status
- `rideRequests`: Active and historical ride requests
- `bids`: Driver bids on ride requests

## Environment Variables

Required Firebase configuration:
- `REACT_APP_FIREBASE_API_KEY`
- `REACT_APP_FIREBASE_AUTH_DOMAIN`
- `REACT_APP_FIREBASE_PROJECT_ID`
- `REACT_APP_FIREBASE_STORAGE_BUCKET`
- `REACT_APP_FIREBASE_MESSAGING_SENDER_ID`
- `REACT_APP_FIREBASE_APP_ID`
- `REACT_APP_FIREBASE_MEASUREMENT_ID`

## Running Both Apps

To run the complete BidCab system:

1. **Customer App** (Port 3001):
   ```bash
   cd ../cab-bidding-system-customer
   npm start
   ```

2. **Driver App** (Port 3002):
   ```bash
   cd cab-bidding-system-driver-new
   npm start
   ```

Both apps share the same Firebase backend and can operate simultaneously.

## Features Overview

### For Drivers
- Professional dashboard with earnings tracking
- Real-time ride request notifications
- Competitive bidding system
- GPS-based location services
- Complete ride history and performance analytics

### Integration
- Seamless integration with customer app
- Shared Firebase backend
- Real-time data synchronization
- Cross-platform compatibility

This project is part of the BidCab ride-hailing platform.
"# customer" 
