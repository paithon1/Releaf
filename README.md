# MatAid

A cross-platform materials discovery app built with Expo and React Native (iOS, Android, Web). Browse sustainable and conventional materials, filter by mechanical and environmental properties, compare materials side by side, and view interactive 3D molecular structures.

## Features

- Curated library of ~50 materials with mechanical, physical, and environmental data
- Search and filter by property ranges (strength, cost, biodegradability, and more)
- Side-by-side comparison of up to 3 materials
- 3D molecular visualization via 3Dmol.js, with structures fetched from PubChem
- Favorites saved locally with AsyncStorage
- Real-time messaging and material sharing via Socket.IO

## Tech Stack

- **Frontend:** Expo, React Native, React Navigation
- **Backend:** Node.js, Express, Socket.IO
- **3D Viewer:** 3Dmol.js in React Native WebView
- **Structures:** PubChem PUG REST API (SMILES → SDF)

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Expo Go app (for mobile testing) or iOS/Android simulator

### Install & Run (App)

```bash
npm install
npm start
```

Then press `i` for iOS simulator, `a` for Android, or `w` for web.

### Install & Run (Backend)

```bash
cd backend
npm install
npm start
```

The backend runs on `http://localhost:3001` by default.

## Project Structure

```
├── App.js              # App entry point
├── components/         # UI components (material cards, 3D viewer, modals)
├── screens/            # App screens (home, chat, profile, auth)
├── navigation/         # React Navigation setup
├── data/               # Materials dataset and institutions
├── utils/              # Auth, API, socket, and data services
└── backend/            # Express + Socket.IO server
```

## License

MIT
