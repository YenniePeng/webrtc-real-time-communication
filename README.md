# WebRTC Real-Time Communication Application

A full-stack real-time communication project built with React, WebRTC and Socket.IO. The application demonstrates browser-based peer-to-peer audio/video communication, room-based collaboration, screen sharing and real-time messaging.

## Project Overview

This project was developed as part of my practical exploration of real-time web communication technologies. It combines a React client with an Express/Socket.IO signalling server and uses WebRTC through `simple-peer` to establish peer-to-peer media connections.

The project helped me understand how client-side interfaces, signalling services and peer-to-peer communication work together in a real-time application.

## Technology Stack

### Front End
- React 17
- Redux / Redux Toolkit
- React Router
- JavaScript
- HTML5 / CSS3
- Axios

### Real-Time Communication
- WebRTC
- simple-peer
- Socket.IO Client
- Browser Media APIs

### Back End
- Node.js
- Express
- Socket.IO
- UUID
- CORS

## Key Features

- Create and join communication rooms
- Real-time peer-to-peer audio and video
- Microphone and camera controls
- Audio-only room option
- Screen sharing
- Participant management
- Room-based text chat
- Direct participant messaging
- Real-time signalling through Socket.IO

## Project Structure

```text
webRTC-real-time-communication/
├── myapp/                  # React client
│   ├── public/
│   └── src/
│       ├── pages/          # Introduction, join-room and room interfaces
│       ├── store/          # Redux state management
│       └── utils/          # WebRTC, WebSocket and API logic
├── server/                 # Express + Socket.IO signalling server
│   └── server.js
├── package.json
└── README.md
```

## Running Locally

### 1. Start the signalling server

```bash
cd server
npm install
node server.js
```

### 2. Start the React client

Open another terminal:

```bash
cd myapp
npm install
npm start
```

The React development server will then open the application in your browser.

> Camera, microphone and screen-sharing features require browser permission. WebRTC media access generally requires a secure context when deployed publicly.

## Software Engineering Experience

Through this project I developed practical experience with:

- Building a client/server real-time application
- Understanding WebRTC peer-to-peer communication
- Implementing signalling with Socket.IO
- Managing media streams and browser device permissions
- Handling application state with Redux
- Designing room and participant workflows
- Implementing public and direct real-time messaging
- Debugging asynchronous communication between multiple clients

Real-time communication was particularly valuable for developing my problem-solving skills because issues can involve several layers at once: browser APIs, application state, signalling events and peer connections.

## Portfolio Context

This repository is part of my software engineering portfolio and reflects my continued technical learning and practical project development. It is presented as a learning and development project rather than a commercial product.
