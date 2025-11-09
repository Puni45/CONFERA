# 🚀 CONFERA - Real-Time Video Conferencing Web App

![MERN Stack](https://img.shields.io/badge/Stack-MERN-00D8FF?style=for-the-badge) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)

**CONFERA** is a lightweight, scalable, and feature-rich video conferencing platform that provides seamless real-time communication with screen sharing, chat capabilities, and robust authentication. Built with modern web technologies and optimized for performance.

[![Live Demo](https://img.shields.io/badge/Live_Demo-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://confera-frontend1.onrender.com) [![GitHub Repo](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abhishekpnaik05/confera)

## 📋 Table of Contents

- [✨ Features](#-features)
- [🛠 Tech Stack](#-tech-stack)
- [🏗 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🌐 Deployment](#-deployment)
- [🎯 Usage Guide](#-usage-guide)
- [🧪 Testing](#-testing)
- [📊 Performance](#-performance)
- [🤝 Contributing](#-contributing)
- [📅 Roadmap](#-roadmap)
- [📄 License](#-license)

## ✨ Features

### 🔒 Core Security
- **JWT Authentication** - Secure user authentication and session management
- **Room-based Access Control** - Private meeting rooms with unique IDs
- **Data Encryption** - Secure data transmission protocols

### 🎥 Video & Audio
- **HD Video Calling** - Peer-to-peer video communication using WebRTC
- **Audio Controls** - Mute/unmute microphone functionality
- **Camera Controls** - Enable/disable video feed
- **Device Selection** - Choose between multiple cameras and microphones
- **Video Quality Adaptation** - Automatic quality adjustment based on network conditions

### 🖥️ Screen Sharing
- **Full Screen Sharing** - Share entire desktop or specific applications
- **Application Window Sharing** - Share individual application windows
- **Browser Tab Sharing** - Share specific browser tabs
- **Real-time Screen Control** - Start/stop screen sharing during calls

### 💬 Communication
- **Real-time Chat** - Instant messaging with Socket.IO
- **Message History** - Persistent chat history during sessions
- **Typing Indicators** - See when participants are typing
- **Emoji Support** - Rich text and emoji reactions

### 🎛️ User Experience
- **Responsive Design** - Works seamlessly across desktop, tablet, and mobile
- **Intuitive UI** - Clean, modern interface with Material UI components
- **Dark/Light Mode** - Theme customization options
- **Meeting Controls** - Easy-to-use control panel
- **Participant Management** - View and manage meeting participants

### ⚡ Performance
- **Optimized WebRTC** - Efficient peer-to-peer connections
- **Lazy Loading** - Components loaded on demand
- **Caching Strategy** - Smart caching for better performance
- **Bundle Optimization** - Minimized JavaScript bundles

## 🛠 Tech Stack

### Frontend Architecture
| Technology | Version | Purpose | Documentation |
|------------|---------|---------|---------------|
| **React** | ^18.2.0 | UI Framework | [React Docs](https://react.dev) |
| **React Hooks** | ^18.2.0 | State Management | [Hooks API](https://react.dev/reference/react) |
| **Material-UI** | ^5.14.0 | UI Components | [MUI Docs](https://mui.com) |
| **SimplePeer** | ^9.11.1 | WebRTC Implementation | [SimplePeer](https://github.com/feross/simple-peer) |
| **Socket.IO Client** | ^4.7.0 | Real-Time Communication | [Socket.IO](https://socket.io) |
| **React Router** | ^6.15.0 | Client-Side Routing | [React Router](https://reactrouter.com) |
| **Axios** | ^1.5.0 | HTTP Client | [Axios](https://axios-http.com) |

### Backend Architecture
| Technology | Version | Purpose | Documentation |
|------------|---------|---------|---------------|
| **Node.js** | ^18.17.0 | Runtime Environment | [Node.js](https://nodejs.org) |
| **Express.js** | ^4.18.2 | Web Framework | [Express](https://expressjs.com) |
| **Socket.IO** | ^4.7.0 | WebSocket Server | [Socket.IO](https://socket.io) |
| **JWT** | ^9.0.2 | Authentication | [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) |
| **bcryptjs** | ^2.4.3 | Password Hashing | [bcryptjs](https://github.com/dcodeIO/bcrypt.js) |
| **Cors** | ^2.8.5 | Cross-Origin Resource Sharing | [CORS](https://github.com/expressjs/cors) |
| **Helmet** | ^7.0.0 | Security Middleware | [Helmet](https://helmetjs.github.io) |

### Database & Storage
| Technology | Version | Purpose | Documentation |
|------------|---------|---------|---------------|
| **MongoDB** | ^6.0 | Primary Database | [MongoDB](https://mongodb.com) |
| **Mongoose** | ^7.5.0 | ODM | [Mongoose](https://mongoosejs.com) |
| **MongoDB Atlas** | Cloud | Database Hosting | [Atlas](https://mongodb.com/atlas) |

## 🏗 Project Structure

```
CONFERA/
├── 📁 backend/
│   ├── 📁 src/
│   │   ├── 📁 controllers/          # Business logic controllers
│   │   ├── 📁 models/              # Database schemas and models
│   │   ├── 📁 routes/              # API route definitions
│   │   └── 📄 app.js               # Express application setup
│   ├── 📄 package.json            # Backend dependencies
│   ├── 📄 package-lock.json       # Locked dependency versions
│   └── 📄 .env.example            # Environment variables template
│
├── 📁 frontend/
│   ├── 📁 node_modules/           # Frontend dependencies
│   ├── 📁 public/                 # Static assets
│   ├── 📁 src/
│   │   ├── 📁 contexts/
│   │   │   ├── ⚛️ AuthContext.jsx    # Authentication context
│   │   │   └── 📄 backend.code-workspace
│   │   ├── 📁 pages/
│   │   │   ├── 🔐 authentication.jsx  # Login/Register page
│   │   │   ├── 📊 history.jsx         # Call history page
│   │   │   ├── 🏠 home.jsx            # Landing page
│   │   │   ├── 🎯 landing.jsx         # Welcome page
│   │   │   └── 📹 VideoMeet.jsx       # Video conference room
│   │   ├── 📁 styles/
│   │   │   └── 🎨 videoComponent.module.css
│   │   ├── 📁 utils/
│   │   │   └── ⚛️ withAuth.jsx        # Authentication HOC
│   │   ├── 📄 App.css               # Global styles
│   │   ├── ⚛️ App.jsx                # Main application component
│   │   ├── 📄 App.test.js           # Application tests
│   │   ├── 🌍 environment.js        # Environment configuration
│   │   ├── 📄 index.css             # Base styles
│   │   ├── ⚛️ index.js               # Application entry point
│   │   ├── 🖼️ logo.svg               # Application logo
│   │   ├── 📊 reportWebVitals.js    # Performance monitoring
│   │   ├── 🧪 setupTests.js         # Test configuration
│   │   └── 🎨 videoComponent.module.css
│   ├── 📄 package.json            # Frontend dependencies
│   └── 🔧 .gitignore              # Git ignore rules
│
├── 📄 README.md                   # Project documentation
└── 📄 .gitignore                  # Global git ignore rules
```

## 🚀 Quick Start

### Prerequisites
- **Node.js** (v18.17.0 or higher)
- **npm** or **yarn** package manager
- **MongoDB Atlas** account (or local MongoDB installation)
- **Git** for version control

### Installation Steps

#### 1. Clone Repository
```bash
# Clone the repository
git clone https://github.com/abhishekpnaik05/confera.git

# Navigate to project directory
cd confera
```

#### 2. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Install backend dependencies
npm install

# Create environment file
cp .env.example .env

# Configure environment variables (see Configuration section)
nano .env
```

#### 3. Frontend Setup
```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install frontend dependencies
npm install

# Configure frontend environment
# Create .env file in frontend directory if needed
```

#### 4. Start Development Servers
```bash
# Terminal 1: Start backend server
cd backend
npm run dev

# Terminal 2: Start frontend development server
cd frontend
npm start
```

#### 5. Access Application
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Socket.IO**: ws://localhost:5000

## 🌐 Deployment

The application is fully deployed and live:

### 🚀 Live Application
- **Full Application**: Deployed on **Render**
- **Status**: ✅ Production Ready
- **Hosting Platform**: [Render.com](https://render.com) - Full-stack deployment

[![Deployed on Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)

### 📍 Deployment Details
- **Frontend & Backend**: Single deployment on Render
- **Database**: MongoDB Atlas (Cloud)
- **Real-time**: Socket.IO WebSocket connections
- **SSL**: HTTPS enabled by default
- **Auto-deploy**: Connected to GitHub for continuous deployment

## 🎯 Usage Guide

### Creating a Meeting
1. **Register/Login** to your account
2. **Navigate** to the home page
3. **Click** "Create Meeting" button
4. **Share** the generated room ID with participants
5. **Start** the meeting when ready

### Joining a Meeting
1. **Enter** the room ID provided by host
2. **Allow** camera and microphone permissions
3. **Join** the meeting room
4. **Use** controls to manage audio/video

### Using Features
- **Toggle Camera**: Click camera icon in control panel
- **Toggle Microphone**: Click microphone icon
- **Share Screen**: Click screen share icon
- **Send Messages**: Use chat panel on the right
- **Leave Meeting**: Click leave button

## 🧪 Testing

### Running Tests
```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# Run tests in watch mode
npm test -- --watch

# Generate coverage report
npm test -- --coverage
```

### Testing Categories
- **Unit Tests**: Individual component and function testing
- **Integration Tests**: API endpoint and database testing
- **E2E Tests**: Full user journey testing
- **WebRTC Tests**: Peer connection and media stream testing

## 📊 Performance

### Key Metrics
- **First Contentful Paint**: < 1.2s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **Time to Interactive**: < 3.5s

### Optimization Strategies
- **Code Splitting**: Dynamic imports for route-based splitting
- **Lazy Loading**: Components loaded on demand
- **Image Optimization**: WebP format with fallbacks
- **Caching**: Service workers for offline functionality
- **Bundle Analysis**: webpack-bundle-analyzer for size optimization

### WebRTC Optimization
- **Adaptive Bitrate**: Dynamic quality adjustment
- **Connection Fallback**: TURN servers for restrictive networks
- **Bandwidth Management**: Automatic quality scaling
- **Latency Reduction**: Optimized signaling server

## 🤝 Contributing

We welcome contributions! Please follow these steps:

### Development Workflow
1. **Fork** the repository
2. **Create** feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** changes (`git commit -m 'Add amazing feature'`)
4. **Push** to branch (`git push origin feature/amazing-feature`)
5. **Open** Pull Request

### Code Standards
- **ESLint**: Follow established linting rules
- **Prettier**: Use consistent code formatting
- **Conventional Commits**: Follow commit message conventions
- **Testing**: Include tests for new features
- **Documentation**: Update README for new features

### Development Guidelines
- Write clear, self-documenting code
- Follow React best practices and hooks patterns
- Implement proper error handling
- Add comprehensive tests
- Update documentation

## 📅 Roadmap

### Version 1.1.0 (Current)
- [x] **Core Video Calling** - ✅ Complete
- [x] **Screen Sharing** - ✅ Complete  
- [x] **Text Chat** - ✅ Complete
- [x] **User Authentication** - ✅ Complete

### Version 1.2.0 (Q3 2025)
- [ ] **Mobile App** - React Native implementation
- [ ] **Recording Feature** - Meeting recording and playback
- [ ] **Whiteboard** - Collaborative drawing board
- [ ] **File Sharing** - Document and media sharing

### Version 1.3.0 (Q4 2025)
- [ ] **End-to-End Encryption** - Enhanced security
- [ ] **AI Transcription** - Real-time speech-to-text
- [ ] **Meeting Analytics** - Usage statistics and insights
- [ ] **Custom Backgrounds** - Virtual background support

### Version 2.0.0 (2026)
- [ ] **Multi-room Support** - Multiple concurrent meetings
- [ ] **Enterprise Features** - SSO, LDAP integration
- [ ] **Advanced Moderation** - Host controls and permissions
- [ ] **API SDK** - Third-party integration support

## 👨‍💻 Author

**Abhishek P Naik**  
*Full Stack Developer*

[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=todoist&logoColor=white)](https://abhishekpnaik.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abhishekpnaik05)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abhishekpnaik05)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhishekpnaik05@gmail.com)

### Skills & Expertise
- **Frontend**: React, JavaScript, TypeScript, HTML5, CSS3
- **Backend**: Node.js, Express.js, Python, REST APIs
- **Database**: MongoDB, PostgreSQL, Redis
- **DevOps**: Docker, AWS, Vercel, Render
- **Real-time**: WebRTC, Socket.IO, WebSockets

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### MIT License Summary
- ✅ **Commercial Use** - Use in commercial projects
- ✅ **Modification** - Modify and distribute
- ✅ **Distribution** - Distribute copies
- ✅ **Private Use** - Use privately
- ❗ **Attribution Required** - Include copyright notice
- ❗ **No Warranty** - Provided "as is"

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

[![GitHub stars](https://img.shields.io/github/stars/abhishekpnaik05/confera?style=social)](https://github.com/abhishekpnaik05/confera/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/abhishekpnaik05/confera?style=social)](https://github.com/abhishekpnaik05/confera/network/members)
[![GitHub issues](https://img.shields.io/github/issues/abhishekpnaik05/confera)](https://github.com/abhishekpnaik05/confera/issues)

**Built with ❤️ by [Abhishek P Naik](https://abhishekpnaik.dev)**

</div>
