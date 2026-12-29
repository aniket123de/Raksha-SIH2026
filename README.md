# Raksha — An AI-Enabled Smart Ambulance

> **Smart India Hackathon 2026** | **Problem Statement ID:** `SIH26203` | **Theme:** Smart Vehicles | **Category:** Software  
> **Team:** `HEXTECHBPPIMT` (Team ID: `165202`) | **Live Demo:** https://rakshasih.vercel.app/

> **Core Goal**: Reduce the critical delay between a medical emergency and life-saving treatment by connecting patients, smart ambulances, doctors, paramedics, hospitals, and emergency control rooms in one unified, role-isolated response network.

---

## Overview

**Raksha** (*An AI-Enabled Smart Ambulance*) is a Smart India Hackathon (SIH 2026) emergency coordination and disaster response web application for *Problem Statement SIH26203 — Student Innovation: Creating intelligent devices to improve commutation sector.*

It combines **6 dedicated operational portals** (the 5-role SIH ecosystem plus a dedicated **Paramedic** portal), a real-time **Three.js 3D Patient Digital Twin**, **Offline-First & SMS Fallback** emergency communication, **GIS routing & LiDAR-assisted rerouting**, **Digital Green Corridor** management for organ transport and critical trauma, **Medical QR Identity**, and **multilingual AI decision-support** tools.

### End-to-End Emergency Pipeline
`1. Patient SOS (Live GPS)` → `2. AI Emergency Assessment` → `3. Smart Ambulance Selection` → `4. Vehicle Activated` → `5. GPS + Traffic + LiDAR Simulation` → `6. Dynamic Rerouting & Green Corridor` → `7. Live Monitoring (Vitals / 3D Digital Twin)` → `8. Doctor & Hospital Pre-Alert & Handover`

> **Current Architecture Note**: Out of the box, the React frontend runs standalone by seeding initial data from `server/data.js` and persisting state in `localStorage` via `src/context/EmergencyContext.jsx`. A standalone Express REST API (`server/index.js`) and PostgreSQL reference schema (`server/schema.sql`) are also included in this repository. See [backend_integration_guide.md](backend_integration_guide.md) for wiring the frontend to the hosted API.

---

## Role-Isolated Portals (6 Portals)

| Portal | File | Core Capabilities |
| :--- | :--- | :--- |
| **Patient Portal** | `src/portals/PatientPortal.jsx` | One-tap Emergency SOS with GPS capture, disaster/emergency categorization, triage assessment, live ambulance tracking, hospital resource directory, on-duty doctor directory, Medical QR card, and multilingual AI prescription simplifier (**English, Hindi, Bengali, Marathi, Tamil**). |
| **Doctor Portal** | `src/portals/DoctorPortal.jsx` | Incoming emergency alerts with ETA and triage severity, Break-Glass emergency access override with audit logging, digital prescriptions & trauma bay orders, AI clinical history summary, and 3D Digital Twin inspection. |
| **Ambulance Portal (Smart Ambulance)** | `src/portals/AmbulancePortal.jsx` | **Smart Ambulance** dispatch & matching, turn-by-turn emergency routing, pre-trip equipment checklist, crew safety SOS, Digital Green Corridor organ transport workflow (cold ischemia timers, temperature telemetry, handover confirmation), LiDAR obstacle detection, smart rerouting, and offline/SMS fallback telemetry. |
| **Paramedic Portal** | `src/portals/ParamedicPortal.jsx` | Pre-hospital trauma workflow, Paramedic AI Assistant (`ParamedicAIAssistant.jsx`), pre-treatment equipment checklist (`PreTreatmentEquipmentChecklist.jsx`), live vitals & ECG logging, and 3D Digital Twin updates. |
| **Hospital Portal** | `src/portals/HospitalPortal.jsx` | Real-time resource management (general beds, ICU beds, ventilators, oxygen reserves, blood bank inventory by group), incoming ambulance arrival countdowns, and trauma bay readiness. |
| **Control Room Portal** | `src/portals/ControlRoomPortal.jsx` | City-wide emergency monitoring, Disaster Swarm Map, smart traffic signal preemption (Green Wave toggle), ambulance/hospital reassignment, multi-ambulance mass-casualty dispatch, inbound SMS feed, and audit log tracking. |

---

## Key Modules & Capabilities

- **Smart Ambulance System**: Equipment-aware Smart Ambulance matching, live GPS & speed telemetry, turn-by-turn routing (`AmbulancePortal.jsx`), pre-trip equipment verification, crew safety SOS, LiDAR obstacle detection (`LidarObstacleDetector.jsx`), smart rerouting (`ReroutingSystem.jsx`), Digital Green Corridor coordination, and offline/SMS fallback support (`offlineSyncService.js`).
- **3D Patient Digital Twin (`Three.js`)**: Real-time anatomical & physiological patient view (`DigitalTwin3D.jsx`, `DigitalTwinModal.jsx`, `digitalTwinService.js`) tracking live vitals, organ status, consciousness, GCS score, ECG rhythm, treatments, medications, and chronological event timeline.
- **Live ECG & Audio Telemetry**: Real-time heart rate ECG waveform visualization (`HeartRateEcgGraph.jsx`) paired with synthesized monitor beep audio (`heartBeeper.js`).
- **Offline-First & SMS Fallback Engine**: Supports 4 connectivity modes — `online`, `weak_network`, `offline`, and `sms_fallback` (`offlineSyncService.js`, `OfflineEmergencyTerminal.jsx`, `OfflineSmsBanner.jsx`, `InboundSmsFeed.jsx`) with local queueing, vitals buffering, and role-specific emergency SMS contacts.
- **GIS Mapping, Green Corridor & Disaster Swarm**: Interactive Leaflet maps (`EmergencyMap.jsx`, `DigitalGreenCorridorMap.jsx`, `DisasterSwarmMap.jsx`), Google Maps handoff helper (`googleMaps.js`), and an emergency map lock screen (`EmergencyMapLockScreen.jsx`).
- **LiDAR Obstacle Detector & Smart Rerouting**: Simulated obstacle detection (`LidarObstacleDetector.jsx`), dynamic rerouting (`ReroutingSystem.jsx`), and routing engine utilities (`routingEngine.js`).
- **Medical QR Identity Card**: Generates scannable emergency patient medical QR codes using `qrcode` (`MedicalQrModal.jsx`) with quick-access summary data.
- **AI Decision-Support Tools**: Multilingual plain-language prescription simplification (`aiService.js`), trauma history summarization, triage severity evaluation, and in-field guidance (`ParamedicAIAssistant.jsx`) with mandatory medical disclaimers.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, Tailwind CSS 3, Lucide React, Canvas Confetti |
| **3D & Mapping** | Three.js, Leaflet, React-Leaflet |
| **Utilities** | `qrcode`, `clsx`, `tailwind-merge` |
| **Backend (Standalone API)** | Node.js, Express 4, CORS (in-memory store seeded from `server/data.js`) |
| **Database Schema** | PostgreSQL reference schema (`server/schema.sql`) |
| **Deployment** | Vercel SPA routing (`vercel.json`) — Live at https://rakshasih.vercel.app/ |

> **Roadmap (from SIH 2026 Architecture)**: Planned production extensions include WebSocket real-time streaming, PostGIS geospatial queries, Redis real-time caching, React Native mobile apps, and live hardware IoT/LiDAR sensor integration. In the current web prototype, telemetry and LiDAR detection run in simulation mode.

---

## Project Structure

```text
Raksha-SIH2026/
├── index.html                  # App entry HTML (Raksha title, Leaflet CSS, fonts)
├── package.json                # Dependencies and npm scripts
├── vite.config.js              # Vite config (dev server on port 3000)
├── vercel.json                 # Vercel SPA rewrite configuration
├── start.bat                   # Windows interactive launcher
├── backend_integration_guide.md# Guide to connect frontend to deployed Express API
├── server/
│   ├── index.js                # Express REST API server (port 5000)
│   ├── data.js                 # Initial seed dataset (users, hospitals, ambulances, etc.)
│   ├── schema.sql              # PostgreSQL relational database schema
│   └── public/                 # Static anatomical/3D preview assets
└── src/
    ├── App.jsx                 # Role-based portal routing & modal orchestration
    ├── main.jsx                # React bootstrap
    ├── context/
    │   └── EmergencyContext.jsx# Centralized state & localStorage persistence
    ├── portals/                # 6 dedicated role portals
    │   ├── PatientPortal.jsx
    │   ├── DoctorPortal.jsx
    │   ├── AmbulancePortal.jsx
    │   ├── ParamedicPortal.jsx
    │   ├── HospitalPortal.jsx
    │   └── ControlRoomPortal.jsx
    ├── components/             # Maps, 3D Digital Twin, Offline Terminal, QR, Modals, etc.
    ├── services/               # aiService, digitalTwinService, offlineSyncService
    ├── utils/                  # routingEngine, googleMaps, heartBeeper, userRoleUtils
    └── assets/                 # Organ & patient 3D visual assets
```

---

## Getting Started

### Prerequisites
- **Node.js** v18+ (v20+ recommended)
- **npm** v9+

### Install & Run Locally

```bash
# 1. Install dependencies
npm install

# 2. Start the frontend dev server (Vite -> http://localhost:3000)
npm run dev

# 3. Optional: Start the standalone Express REST API (http://localhost:5000)
npm run server
```

### Build & Preview

```bash
# Build production bundle into dist/
npm run build

# Preview production build locally
npm run preview
```

### Windows Quick Launcher
Run `start.bat` to choose between:
1. Vite Development Server (`http://localhost:3000`)
2. Production Preview (`http://localhost:4173`)
3. Express REST API Server (`http://localhost:5000`)

---

## Demo Accounts (Seed Data)

All pre-configured demo accounts in `server/data.js` use password: **`password123`**

| Role | Username | Display Name |
| :--- | :--- | :--- |
| **Patient** | `patient.rahul` | Rahul Verma |
| **Patient** | `patient.sunita` | Sunita Sharma |
| **Doctor** | `doctor.ananya` | Dr. Ananya Sen |
| **Doctor** | `doctor.arvind` | Dr. Arvind Mehta |
| **Ambulance** | `ambulance.vikram` | Vikram Singh (`DL-01-EA-1081`) |
| **Ambulance** | `ambulance.aslam` | Mohd. Aslam (`DL-02-EA-2044`) |
| **Paramedic** | `paramedic.rajesh` | Paramedic Rajesh Sharma (ALS Lead) |
| **Paramedic** | `emt.amit` | EMT Amit Verma |
| **Hospital** | `hospital.apollo` | Apollo ER Administrator |
| **Control Room** | `control.operator` | Officer Rajeev Kumar |

---

## Express REST API Endpoints (`server/index.js`)

| Category | Method & Endpoint | Description |
| :--- | :--- | :--- |
| **System** | `GET /api/health`, `GET /api/data`, `GET /api/schema`, `POST /api/reset-demo` | Health status, full snapshot, PostgreSQL schema, demo reset |
| **Auth** | `GET /api/auth/users`, `POST /api/auth/login` | Demo user list and role-checked login token generation |
| **Emergencies & SOS** | `POST /api/sos`, `POST /api/triage`, `PUT /api/emergencies/:id/status`, `POST /api/emergencies/:id/reassign`, `POST /api/emergencies/:id/dispatch-multiple` | SOS dispatch, smart ambulance/hospital matching, triage updates, mass-casualty dispatch |
| **Ambulances** | `GET /api/ambulances`, `PUT /api/ambulances/:id/status`, `PUT /api/ambulances/:id/equipment` | Telemetry, status updates, and equipment verification |
| **Hospitals & Doctors** | `GET /api/hospitals`, `PUT /api/hospitals/:id/resources`, `GET /api/doctors`, `POST /api/doctors/notes`, `POST /api/prescriptions`, `POST /api/consent/break-glass` | Resource updates, clinical notes, prescriptions, break-glass override |
| **Green Corridor & Organs** | `GET /api/organ-transport`, `PUT /api/organ-transport/:id/status`, `POST /api/green-corridor/toggle` | Organ transport tracking and traffic signal preemption |
| **3D Digital Twin** | `GET /api/digital-twins`, `GET /api/digital-twin/:id`, `POST /api/digital-twin/:id/vitals`, `POST /api/digital-twin/:id/treatment`, `POST /api/digital-twin/:id/medication`, `POST /api/digital-twin/:id/update` | Digital Twin initialization, vitals, treatments, medications, status timeline |
| **AI & Comms** | `POST /api/ai/translate`, `POST /api/ai/summarize-history`, `POST /api/control-room/message`, `GET /api/audit-logs`, `PUT /api/patients/:id` | Multilingual simplification, clinical summary, dispatch comms, audit trail, patient profile |

---

## Security, Privacy & Academic Disclaimer

- **Role-Based Access Control (RBAC)**: Separate operational workspaces and permissions for Patients, Doctors, Ambulances, Paramedics, Hospitals, and Control Room Operators.
- **Audit Logging**: Logs login events, SOS dispatches, break-glass medical access, Digital Twin updates, resource updates, and Green Corridor toggles.
- **Emergency Numbers (India)**: Ambulance **108** | Unified Emergency / Police / Disaster **112** | Medical Helpline **102**.
- **Disclaimer**: *Raksha is an academic and Smart India Hackathon (SIH) prototype built for decision support and emergency coordination simulation. AI outputs and telemetry views do not replace qualified medical professionals or official government emergency services.*
