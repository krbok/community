<div align="center">

# 💬 Community Chat

**A real-time chat app with direct messages, channels and file sharing, built on the MERN stack and Socket.IO.**

![React](https://img.shields.io/badge/React%2018-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

</div>

## Features

- **Direct messages** delivered instantly over Socket.IO to both sender and recipient
- **Channels** for group chat, with members notified the moment a channel is created
- **Sign up and login** with JWT in cookies and bcrypt-hashed passwords
- **Profiles** with avatar upload
- **File and image sharing** in chats
- **Contact search** and message history
- **Emoji picker** and a clean UI built with Radix UI components and Tailwind
- **Practice zone** page alongside the chat

## Tech stack

| Layer | Tools |
| --- | --- |
| Client | React 18, Vite, React Router, Radix UI, Tailwind CSS, Axios, socket.io-client |
| Server | Node.js, Express, Socket.IO, Mongoose, JWT, bcrypt, Multer, Helmet, compression |
| Database | MongoDB |

## Getting started

```bash
git clone https://github.com/krbok/community.git
cd community
```

**Server**

```bash
cd server
npm install
```

Create `server/.env` with your own values:

```
PORT=8747
JWT_KEY=your_jwt_secret
ORIGIN=http://localhost:5173
DATABSE_URL=your_mongodb_connection_string
```

```bash
npm start
```

**Client**

```bash
cd client
npm install
```

Create `client/.env`:

```
VITE_SERVER_URL=http://localhost:8747
```

```bash
npm run dev
```

## Project structure

```
client/src/pages/     auth, chat, profile, practice-zone
client/src/components shared UI
server/controllers/   auth, contacts, messages, channels
server/model/         User, Message, Channel
server/routes/        REST endpoints
server/socket.js      real-time events
```

## Author

**Kritik** · [GitHub](https://github.com/krbok) · [Portfolio](https://krbok.github.io)
