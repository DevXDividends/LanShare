<div align="center">

```
██╗      █████╗ ███╗   ██╗███████╗██╗  ██╗ █████╗ ██████╗ ███████╗
██║     ██╔══██╗████╗  ██║██╔════╝██║  ██║██╔══██╗██╔══██╗██╔════╝
██║     ███████║██╔██╗ ██║███████╗███████║███████║██████╔╝█████╗
██║     ██╔══██║██║╚██╗██║╚════██║██╔══██║██╔══██║██╔══██╗██╔══╝
███████╗██║  ██║██║ ╚████║███████║██║  ██║██║  ██║██║  ██║███████╗
╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝
```

### **Local-first file sharing, chat & collaboration — no cloud, no accounts.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)](https://webrtc.org/)
[![Version](https://img.shields.io/badge/version-4.0.0-orange?style=flat-square)]()

> LanShare works entirely on your local network. No cloud servers, no subscriptions, no data leaving your machine.

</div>

---

## 📡 What Is LanShare?

**LanShare** is a self-hosted LAN peer-to-peer platform. Devices on the same Wi-Fi discover each other automatically, then exchange files and chat in real time — directly between browsers, with no internet required.

Each device runs a lightweight Python/FastAPI backend for signaling. The React frontend handles the UI. Peers connect via **WebRTC** for direct transfers, falling back to **WebSocket** or **HTTP relay** when needed.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🔍 | **Auto-discovery** | mDNS/Zeroconf — peers appear automatically |
| 💬 | **Real-time chat** | Instant messaging with read receipts |
| 🖼️ | **Image sharing** | Paste from clipboard or pick files, inline preview |
| 📁 | **P2P file transfer** | Direct WebRTC data channels, chunked 64KB |
| 👁️ | **File preview** | View images, PDFs, and text files before saving |
| ✅ | **Read receipts** | Double-tick delivery + read indicators |
| 🔐 | **Trust system** | Explicitly trust or block peers |
| 🚪 | **Rooms** | 6-character code to create group chat & file broadcast |
| 📡 | **1:N file broadcast** | Send a file to all room members simultaneously |
| 🌐 | **3-tier transport** | WebRTC → WebSocket → HTTP relay, auto fallback |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        DEVICE A                              │
│   Browser (React) ◄──WS──► FastAPI Backend                  │
│        │                        │                            │
│    WebRTC P2P              mDNS Discovery                    │
└────────┼───────────────────────────────────────────-─────────┘
         │ WebRTC DataChannel (direct, encrypted)
         │ HTTP / WebSocket (relay / signaling)
┌────────┼─────────────────────────────────────────────────────┐
│   Browser (React) ◄──WS──► FastAPI Backend                  │
│        │                        │                            │
│    WebRTC P2P              mDNS Discovery                    │
│                        DEVICE B                              │
└──────────────────────────────────────────────────────────────┘
```

**Transport priority:**
```
Tier 1 — WebRTC DataChannel   (fastest, direct, encrypted)
Tier 2 — Peer WebSocket       (fast, persistent)
Tier 3 — HTTP Relay           (guaranteed delivery fallback)
```

---

## 🚦 Getting Started

### Prerequisites
- Python **3.10+**
- Node.js **18+**

---

### 1️⃣ Clone the repository

```bash
git clone https://github.com/DevXDividends/LanShare.git
cd LanShare
```

### 2️⃣ Backend setup

```bash
cd backend

python -m venv venv

# Windows
venv\Scripts\activate
# Mac / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3️⃣ Frontend setup

```bash
cd frontend
npm install
npm run build
```

### 4️⃣ Run

```bash
cd backend
python main.py
```

> Open `http://localhost:7734` in your browser.
> On other devices, open `http://<your-LAN-IP>:7734`

To change the port:
```bash
# Windows
set LANSHARE_PORT=8080 && python main.py

# Mac / Linux
LANSHARE_PORT=8080 python main.py
```

---

## 📖 How to Use

```
1. Open LanShare on two devices on the same Wi-Fi
2. Peers appear in the sidebar automatically (within ~5 seconds)
3. Click a peer → Trust them
4. Start chatting, sending files, or create a Room
```

**Rooms** — click Room tab → Create Room → share the 6-character code.
No trust required inside a room; members can chat and receive file broadcasts immediately.

---

## 📂 Project Structure

```
LanShare/
│
├── backend/
│   ├── main.py                    # FastAPI app, all routes & WebSocket endpoints
│   ├── signaling/
│   │   └── signaling_manager.py   # Peer state, rooms, message routing
│   ├── discovery/
│   │   └── mdns_service.py        # mDNS announce + IP scan fallback
│   ├── trust/
│   │   └── trust_manager.py       # Trust/block state → trust_store.json
│   └── requirements.txt
│
└── frontend/
    └── src/
        ├── App.jsx
        ├── context/AppContext.jsx  # Global state, all peer actions
        ├── webrtc/WebRTCManager.js # RTCPeerConnection, chunked file transfer
        └── components/             # UI panels: Chat, Room, Transfer, Peers
```

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/info` | Device ID, name, IP, port, uptime |
| `GET` | `/api/peers` | All peers with trust state |
| `POST` | `/api/trust/:id` | Trust a peer |
| `DELETE` | `/api/trust/:id` | Untrust a peer |
| `POST` | `/api/block/:id` | Block a peer |
| `DELETE` | `/api/block/:id` | Unblock a peer |
| `GET` | `/api/room/:code` | Get room info by code |
| `POST` | `/relay/signal` | WebRTC signaling relay |
| `POST` | `/relay/chat` | Chat message relay |
| `POST` | `/relay/peer` | Generic peer relay (room sync, read receipts) |
| `WS` | `/ws` | Frontend event stream |
| `WS` | `/peer/:id` | Peer-to-peer persistent link |

---

## ⚙️ Configuration

| Variable | Default | Description |
|---|---|---|
| `LANSHARE_PORT` | `7734` | Backend server port |

Heartbeat settings in `signaling_manager.py`:
```python
HEARTBEAT_INTERVAL = 12   # seconds between checks
OFFLINE_THRESHOLD  = 40   # seconds before peer marked offline
```

---

## 🗺️ Roadmap

- [ ] Clipboard sync across devices
- [ ] Persistent rooms (survive backend restart)
- [ ] Folder transfer (recursive directory send)
- [ ] PIN-protected rooms
- [ ] Transfer resume from last byte

---

## 🤝 Contributing

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature"
git push origin feature/your-feature
# → Open a Pull Request
```

---

<div align="center">

No cloud. No tracking. No subscriptions. Just your devices talking to each other.

*Drop a ⭐ if LanShare saved you from emailing files to yourself.*

</div>