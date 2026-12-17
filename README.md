
<div align="center">

<!-- Animated SIH Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,40:075985,100:06B6D4&height=220&section=header&text=TOURIST%20SAFETY%20SYSTEM&fontSize=35&fontColor=FFFFFF&fontAlignY=35&animation=fadeIn&desc=SMART%20INDIA%20HACKATHON%20%7C%20SIH25002&descSize=18&descAlignY=58"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=22D3EE&center=true&vCenter=true&width=750&lines=Smart+Tourist+Safety+Monitoring;AI-Powered+Anomaly+Detection;Real-Time+Geo-Fencing+%26+SOS;Blockchain-Based+Digital+Identity;Team+Neural+Nexus"/>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

<br/>

**SIH25002 — Smart Tourist Safety Monitoring & Incident Response System**

*Technology for safer journeys and smarter incident response.*

### 👥 Team Neural Nexus

</div>

---

## ◈ About The Project

The **Tourist Safety System** is a smart tourist monitoring and incident response prototype developed for the Smart India Hackathon problem statement **SIH25002**.

The system aims to improve tourist safety through real-time location monitoring, AI-based anomaly detection, geo-fencing, blockchain-based digital identity, and emergency SOS alerts.

The initial SIH submission was a static frontend prototype. This rebuilt version introduces a functional FastAPI backend, database integration, machine learning inference, and optional blockchain connectivity.

The goal is to move beyond a visual demonstration and build a more realistic, integrated tourist safety solution.

---

## ◈ Problem Statement

Tourists visiting unfamiliar locations may face safety risks, emergencies, and difficulties accessing timely assistance.

Traditional monitoring approaches may lack:

- Real-time tourist location visibility.
- Early identification of unusual movement patterns.
- Location-based danger notifications.
- Reliable digital identity verification.
- Centralized incident monitoring and response.

**Our approach:** Integrate AI, geo-fencing, digital identity, and incident management into a unified platform.

---

## ◈ Core Features

<table>
<tr>
<td width="50%">

### 🪪 Digital Tourist ID
JWT-based identity verification with optional blockchain registration.

</td>
<td width="50%">

### 📍 Smart Geo-Fencing
Server-side risk-zone detection using geographical distance calculations.

</td>
</tr>
<tr>
<td width="50%">

### 🤖 AI Anomaly Detection
IsolationForest model and explainable rule-based detection.

</td>
<td width="50%">

### 🚨 Emergency SOS
Database-backed SOS alerts with optional Twilio SMS dispatch.

</td>
</tr>
<tr>
<td width="50%">

### 🖥️ Police Dashboard
Live tourist locations, incident alerts, and heatmap visualization.

</td>
<td width="50%">

### 📡 Offline-Aware Response
SMS-based safety notifications and database-first incident recording.

</td>
</tr>
</table>

---

## ◈ System Architecture

```mermaid
flowchart TD
    A(["👤 Tourist"]) --> B["🌐 Web Application"]
    B --> C["⚡ FastAPI Backend"]

    C --> D[("🗄️ SQLite Database")]
    C --> E["📍 Geo-Fencing Engine"]
    C --> F["🤖 AI Anomaly Detection"]
    C --> G["🪪 JWT Digital Identity"]
    C --> H["🚨 SOS Management"]

    G -.-> I["⛓️ Solidity Smart Contract"]
    E --> J["📱 Twilio SMS"]
    H --> J

    F --> K["📊 Incident Alerts"]
    E --> K
    H --> K

    K --> L["👮 Police Dashboard"]
    L --> M["🗺️ Live Map & Heatmap"]

    style A fill:#075985,color:#fff,stroke:#22d3ee
    style C fill:#164e63,color:#fff,stroke:#22d3ee
    style F fill:#155e75,color:#fff,stroke:#67e8f9
    style L fill:#075985,color:#fff,stroke:#22d3ee
    style I fill:#334155,color:#fff,stroke:#22d3ee
```

---

## ◈ The Five Major Problem Areas

### 01. Tamper-Evident Digital Identity

- Server-side JWT signing.
- Automatic token expiration.
- Optional blockchain identity registration.
- Solidity smart contract for identity verification.
- Only identity hashes are stored on-chain.

### 02. Proactive Danger Prevention

- Real-time tourist location monitoring.
- Haversine-based distance calculations.
- Database-managed risk zones.
- Automatic zone-entry alerts.
- Twilio SMS safety notifications when configured.

### 03. AI-Based Anomaly Detection

Two detection approaches are implemented:

**Rule-Based Detection**
- Prolonged inactivity.
- Implausible travel speed.
- Repeated entries into risk zones.

**Machine Learning Detection**
- IsolationForest anomaly detection.
- Movement-pattern analysis.
- Feature extraction from recent location history.
- Synthetic training data for the prototype.

### 04. Real-Time Incident Dashboard

- Officer authentication.
- Live tourist location visualization.
- Incident alert monitoring.
- WebSocket updates.
- HTTP polling fallback.
- Map-based heatmap visualization.

### 05. Emergency SOS & Offline-Aware Support

- SOS alert storage in the database.
- Optional SMS dispatch notifications.
- Tourist-side emergency button.
- IoT-band interface connected to the backend SOS endpoint.

---

## ◈ Technology Stack

<div align="center">

### Backend & Machine Learning

<img src="https://skillicons.dev/icons?i=python,fastapi,sqlite,sklearn"/>

### Frontend

<img src="https://skillicons.dev/icons?i=html,css,js,bootstrap"/>

### Blockchain & Development

<img src="https://skillicons.dev/icons?i=solidity,git,github"/>

</div>

| Technology | Purpose |
|:---|:---|
| Python | Backend and application logic |
| FastAPI | REST API and WebSocket |
| SQLite | Data storage |
| Scikit-learn | IsolationForest anomaly detection |
| JWT | Authentication and identity |
| Solidity | Digital identity smart contract |
| Web3.py | Blockchain integration |
| Twilio | SMS notifications |
| Leaflet | Interactive maps |
| Leaflet.heat | Heatmap visualization |
| HTML, CSS, JavaScript | Frontend development |
| Bootstrap 5 | Responsive UI |

---

## ◈ Backend API Overview

| Endpoint | Method | Purpose |
|:---|:---:|:---|
| `/api/register` | POST | Tourist registration |
| `/api/verify/{token}` | GET | Digital ID verification |
| `/api/location/ping` | POST | Location monitoring |
| `/api/anomaly/check/{tourist_id}` | POST | Anomaly detection |
| `/api/sos` | POST | Emergency SOS |
| `/api/auth/login` | POST | Officer login |
| `/api/zones` | GET | Retrieve risk zones |
| `/api/zones` | POST | Create risk zones |
| `/api/zones` | DELETE | Remove risk zones |
| `/api/reports` | GET/POST | Incident reports |

---

## ◈ Project Workflow

```mermaid
flowchart TD
    A(["🚀 Start Application"]) --> B["👤 Tourist Registration"]
    B --> C["🪪 Generate JWT Digital ID"]
    C --> D["📍 Send Location Updates"]

    D --> E["🗺️ Check Risk Zones"]
    E --> F["🤖 Analyze Movement Patterns"]

    F --> G{"⚠️ Suspicious Activity?"}

    G -->|Yes| H["🚨 Generate Incident Alert"]
    G -->|No| I["✅ Continue Monitoring"]

    E --> J{"📍 Entered Risk Zone?"}
    J -->|Yes| K["📱 Send Safety SMS"]
    J -->|No| I

    H --> L["👮 Police Dashboard"]
    K --> L
    I --> D

    L --> M["📊 Monitor & Respond"]
    M --> D

    style A fill:#075985,color:#fff,stroke:#22d3ee
    style H fill:#991b1b,color:#fff,stroke:#f87171
    style L fill:#164e63,color:#fff,stroke:#22d3ee
```

---

## ◈ Project Structure

```text
Tourist-Safety-System/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── auth.py
│   ├── deps.py
│   ├── zones.py
│   ├── sms.py
│   │
│   ├── ml/
│   │   ├── features.py
│   │   ├── train_model.py
│   │   ├── anomaly_model.py
│   │   └── model.joblib
│   │
│   ├── blockchain/
│   │   ├── contracts/
│   │   │   └── TouristID.sol
│   │   ├── abi.json
│   │   ├── web3_client.py
│   │   └── deploy.py
│   │
│   ├── routers/
│   │   ├── tourist_id.py
│   │   ├── geofence.py
│   │   ├── anomaly.py
│   │   ├── sos.py
│   │   ├── auth.py
│   │   ├── zones.py
│   │   ├── reports.py
│   │   └── dashboard.py
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── form.html
│   ├── map.html
│   ├── sos.html
│   ├── dbpolice.html
│   ├── iot.html
│   ├── report.html
│   ├── js/
│   └── css/
│
└── README.md
```

---

## ◈ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Tourist-Safety-System/backend
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the ML Model

```bash
python ml/train_model.py
```

### 5. Start the Backend

```bash
uvicorn main:app --reload --port 8000
```

### 6. Open the Application

```text
http://localhost:8000
```

FastAPI serves the frontend directly.

The police dashboard is available at:

```text
http://localhost:8000/dbpolice.html
```

A demo officer account is created automatically on first startup. Check the backend console for its generated password.

---

## ◈ Environment Configuration

Optional integrations can be configured using environment variables.

| Variable | Purpose |
|:---|:---|
| `JWT_SECRET_KEY` | JWT signing secret |
| `TWILIO_SID` | Twilio account SID |
| `TWILIO_TOKEN` | Twilio authentication token |
| `TWILIO_FROM` | Twilio sender number |
| `DISPATCH_TO_NUMBER` | Emergency dispatch number |
| `CHAIN_RPC_URL` | Blockchain RPC endpoint |
| `CHAIN_PRIVATE_KEY` | Testnet wallet private key |
| `CHAIN_CONTRACT_ADDRESS` | Deployed smart contract address |

**Security:** Never commit private keys, credentials, or production secrets to GitHub. Use environment variables and a local `.env` file excluded through `.gitignore`.

---

## ◈ Current Limitations & Future Scope

| Area | Current Status |
|:---|:---|
| Digital ID | JWT working; blockchain integration optional and not end-to-end tested |
| Geo-Fencing | Backend implementation with database-managed zones |
| AI Detection | IsolationForest trained on synthetic data |
| Dashboard | WebSocket with HTTP polling fallback |
| SMS | Requires personal Twilio configuration |
| IoT Hardware | Interface prototype; no physical device integration |
| Scalability | Single-process prototype; distributed messaging not implemented |

### Future Improvements

- Train the anomaly detection model using real tourist movement data.
- Deploy and test the blockchain contract on a test network.
- Integrate actual IoT panic-button hardware.
- Connect with authorized emergency response infrastructure.
- Implement scalable event-driven WebSocket broadcasting.
- Improve production security and access controls.

---

## ◈ Team & Contributions

<div align="center">

### 🚀 NEURAL NEXUS

*Building technology for safer tourism.*

</div>

This project is a collaborative effort by Team Neural Nexus for Smart India Hackathon problem statement SIH25002.

### My Contribution

**Jahangir Ali — Software Tester & Project Support Member**

My responsibilities in the team include:

- Testing application features and workflows.
- Identifying bugs and reporting unexpected behaviour.
- Supporting team members during development.
- Helping validate functionality across different modules.
- Assisting with project documentation and improvements.

*Contributing to the project through testing, collaboration, and continuous support.*

---

<div align="center">

### 🛡️ Safer Tourism. Smarter Technology. Faster Response.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=3000&pause=1000&color=22D3EE&center=true&vCenter=true&width=550&lines=Powered+by+Team+Neural+Nexus;AI+%7C+Geo-Fencing+%7C+Blockchain;Technology+for+Tourist+Safety"/>

<br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,50:075985,100:020617&height=110&section=footer"/>

</div>
