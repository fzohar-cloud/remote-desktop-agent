# Remote Desktop Agent

🖥️ **Remote desktop support tool for technical support** - bidirectional screen sharing and remote control

A complete solution for technical support teams to remotely access and control Windows machines for maintenance and troubleshooting.

## 🎯 Features

- ✅ **Bidirectional Connection** - Both technician and client can initiate
- ✅ **Screen Sharing** - Real-time screen streaming with compression
- ✅ **Remote Control** - Full mouse and keyboard control
- ✅ **Multi-Client Support** - Connect to multiple devices simultaneously
- ✅ **Secure Encryption** - TLS + AES-256 end-to-end encryption
- ✅ **Windows Service** - Background agent running on client machines
- ✅ **Modern UI** - Beautiful Electron desktop application
- ✅ **Lightweight** - Minimal resource usage
- ✅ **Cross-Machine** - Server relay architecture for reliable connections

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│   Server Relay (Signaling & Security)   │
│      Node.js + WebSocket + AES-256      │
└──────────────┬──────────────────────────┘
               │
      ┌────────┴────────┐
      │                 │
   Agent          Operator
 (Windows Service)  (Desktop App)
   Client PC       Technician PC
```

## 📦 Project Structure

```
remote-desktop-agent/
├── server/                 # Backend server (Node.js)
├── desktop-app/            # Technician desktop app (Electron)
├── agent/                  # Client-side agent (Node.js + Windows Service)
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- Windows 10+
- Git

### 1. Server Setup

```bash
cd server
npm install
npm start
```

### 2. Desktop App (Technician)

```bash
cd desktop-app
npm install
npm start
```

### 3. Agent (Client)

```bash
cd agent
npm install
npm start
```

## 🔒 Security

- **Encryption**: AES-256-GCM for all data in transit
- **TLS/SSL**: Secure WebSocket connections
- **Authentication**: Token-based session management

## 📄 License

MIT License - See LICENSE file

---

**Built with ❤️ for technical support teams**
