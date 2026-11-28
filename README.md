<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=34&duration=2800&pause=900&color=42D9A8&center=true&vCenter=true&repeat=true&width=900&height=70&lines=POCKETPRINTER;Your+printer.+Now+wireless.;USB+%E2%86%92+Android+%E2%86%92+Wi-Fi" alt="PocketPrinter animated title" />

<p>
  <strong>Turn a USB printer into a secure, remotely accessible Wi-Fi printer.</strong>
</p>

<p>
  An Android device becomes the printer node, while a FastAPI cloud service coordinates
  uploads, print jobs, device pairing, and live status updates.
</p>

<br/>

<a href="https://github.com/madhav-manchanda/PocketPrinter/stargazers"><img src="https://img.shields.io/github/stars/madhav-manchanda/PocketPrinter?style=for-the-badge&logo=github&label=STARS&color=42D9A8&labelColor=101820" alt="GitHub stars" /></a>
<a href="https://github.com/madhav-manchanda/PocketPrinter/network/members"><img src="https://img.shields.io/github/forks/madhav-manchanda/PocketPrinter?style=for-the-badge&logo=git&color=42D9A8&labelColor=101820" alt="GitHub forks" /></a>
<a href="https://github.com/madhav-manchanda/PocketPrinter/issues"><img src="https://img.shields.io/github/issues/madhav-manchanda/PocketPrinter?style=for-the-badge&logo=github&color=42D9A8&labelColor=101820" alt="GitHub issues" /></a>
<a href="./LICENSE"><img src="https://img.shields.io/github/license/madhav-manchanda/PocketPrinter?style=for-the-badge&color=42D9A8&labelColor=101820" alt="MIT License" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/ANDROID-KOTLIN-101820?style=flat-square&logo=android&logoColor=3DDC84" alt="Android Kotlin" />
<img src="https://img.shields.io/badge/API-FASTAPI-101820?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
<img src="https://img.shields.io/badge/WEB-REACT-101820?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TRANSPORT-USB_OTG-101820?style=flat-square&logo=usb&logoColor=white" alt="USB OTG" />
<img src="https://img.shields.io/badge/LICENSE-MIT-101820?style=flat-square&logo=opensourceinitiative&logoColor=white" alt="MIT" />

<br/><br/>

<a href="#-overview">OVERVIEW</a> &nbsp;·&nbsp;
<a href="#-how-it-works">HOW IT WORKS</a> &nbsp;·&nbsp;
<a href="#-features">FEATURES</a> &nbsp;·&nbsp;
<a href="#-getting-started">GETTING STARTED</a> &nbsp;·&nbsp;
<a href="#-api">API</a> &nbsp;·&nbsp;
<a href="#-security">SECURITY</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:42D9A8,50:1C9C88,100:101820&height=3&section=header" width="100%" alt="" />

</div>

## ✦ Overview

PocketPrinter connects a USB printer to an Android device and makes it available over a network through a browser dashboard and a FastAPI cloud service.

The Android device is the **printer node**. It discovers the USB printer, renders and encodes documents, and sends the resulting data to the printer over USB. The backend coordinates devices and print jobs; it does not impersonate the physical printer.

<div align="center">

| Browser dashboard | Cloud coordinator | Android printer node | USB printer |
|:---:|:---:|:---:|:---:|
| Upload & control | Queue & delivery | Render & transmit | Print |

</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=2500&pause=700&color=42D9A8&center=true&vCenter=true&width=760&height=32&lines=No+Wi-Fi+printer+required.;Keep+the+USB+printer.+Add+an+Android+bridge.;Built+for+observable%2C+recoverable+print+jobs." alt="Animated project principles" />
</div>

> [!IMPORTANT]
> **Project status:** Active development / proof of concept  
> **API version:** `1` · **Android target:** Android 8.0+ with USB Host / OTG support  
> Printer compatibility depends on the USB interface and printer command language. Detection alone does not guarantee every model or print mode will work.

## ✦ How it works

<div align="center">

```mermaid
flowchart LR
    A["🌐 Browser dashboard"] -->|"HTTPS / WebSocket"| B["☁️ FastAPI cloud"]
    B --> C[("Database + document storage")]
    B -->|"Authenticated agent API"| D["📱 Android printer node"]
    D -->|"USB Host / OTG"| E["🖨️ USB printer"]

    classDef client fill:#132D35,stroke:#42D9A8,color:#EAFBF5
    classDef service fill:#202B40,stroke:#8D9EFF,color:#F4F5FF
    classDef data fill:#19382F,stroke:#42D9A8,color:#EAFBF5
    class A,D,E client
    class B service
    class C data
```

</div>

### The print journey

```text
  01  UPLOAD       Select a document in the browser
       │
       ▼
  02  QUEUE        Backend validates and creates a print job
       │
       ▼
  03  DELIVERY     Android agent claims a job using a lease
       │
       ▼
  04  RENDER       Device verifies, renders, and encodes pages
       │
       ▼
  05  TRANSMIT     Data is streamed to the printer over USB
       │
       ▼
  06  CONFIRM      Progress and final state return to the dashboard
```

## ✦ Features

<table>
<tr>
<td width="50%" valign="top">

### 📱 Android printer node
- USB printer discovery
- USB Host / OTG communication
- Document rendering and page processing
- Chunked USB bulk transfer
- Device pairing and heartbeat

</td>
<td width="50%" valign="top">

### ☁️ Remote print service
- FastAPI backend
- Browser-based print console
- Central print queue
- Device authentication and leases
- Job progress and WebSocket events

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📄 Document handling
- PDF documents
- Common raster images
- TXT documents
- Selected TIFF inputs
- Paper, orientation, copies, scaling, margins, and page ranges

</td>
<td width="50%" valign="top">

### 🛡️ Reliability
- SHA-256 document integrity
- Idempotency keys
- Lease renewal and retries
- Explicit uncertain job outcomes
- Cancellation and reconciliation flow

</td>
</tr>
</table>

## ✦ Architecture

The repository is split into independently understandable application areas.

| Directory | Responsibility |
|:---|:---|
| [`app/`](./app) | Native Kotlin Android app, USB discovery, rendering, queueing, and printing |
| [`backend/app/`](./backend/app) | FastAPI routes, authentication, device leases, job state, storage, and WebSockets |
| [`frontend/src/`](./frontend/src) | React/Vite dashboard for connection, upload, queue, and job control |
| [`web/`](./web) | Server-served dashboard assets |
| [`deploy/`](./deploy) | Nginx and service deployment configuration |

### Print job lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> ASSIGNED: Agent lease
    ASSIGNED --> DOWNLOADING
    DOWNLOADING --> READY
    READY --> PRINTING
    PRINTING --> COMPLETED: Confirmed USB transmission
    PRINTING --> FAILED: Known failure
    PRINTING --> UNCERTAIN: Output cannot be confirmed
    QUEUED --> CANCEL_REQUESTED: Operator cancel
    ASSIGNED --> CANCEL_REQUESTED: Operator cancel
    DOWNLOADING --> CANCEL_REQUESTED: Operator cancel
    READY --> CANCEL_REQUESTED: Operator cancel
    CANCEL_REQUESTED --> CANCELLED: Agent acknowledgement
    FAILED --> QUEUED: Retry
    UNCERTAIN --> QUEUED: Reconcile as not printed
    UNCERTAIN --> COMPLETED: Reconcile as printed
```

<details>
<summary><strong>View first-time device pairing sequence</strong></summary>

```mermaid
sequenceDiagram
    autonumber
    participant A as Android printer node
    participant C as PocketPrint Cloud
    participant U as Browser operator
    participant D as Database

    U->>C: Create pairing session
    C-->>U: One-time pairing code
    A->>C: GET /health
    C-->>A: API v1
    A->>C: POST /api/devices/pair
    C->>D: Validate code and create device credential
    D-->>C: Device registered
    C-->>A: Revocable device token
    A->>A: Encrypt URL and token with Android Keystore
    Note over A,C: Pairing code is not retained
```

</details>

<details>
<summary><strong>View remote print job sequence</strong></summary>

```mermaid
sequenceDiagram
    autonumber
    participant U as Browser dashboard
    participant C as FastAPI cloud
    participant S as Document storage
    participant D as Database
    participant A as Android agent
    participant P as USB printer

    U->>C: POST /api/jobs
    C->>S: Store original document
    S-->>C: Storage key and SHA-256
    C->>D: Create QUEUED job
    C-->>U: Job ID and state
    C-->>A: WebSocket new_job notification
    A->>C: GET /api/device/jobs/next
    C->>D: Claim job and create lease
    C-->>A: Job metadata and lease token
    A->>C: Download document
    C-->>A: Document bytes and checksum
    A->>A: Verify, render, and encode
    loop Each scheduled page
        A->>P: USB bulk stream
        A->>C: Progress and page events
    end
    A->>C: Complete or fail
    C->>D: Persist canonical job state
    C-->>U: WebSocket status event
```

</details>

## ✦ Getting started

PocketPrinter consists of three parts: the backend, the Android printer node, and the web dashboard. Configure each part before attempting a remote print.

### 1. Clone the repository

```bash
git clone https://github.com/madhav-manchanda/PocketPrinter.git
cd PocketPrinter
```

### 2. Backend

The backend source is in `backend/`. Configure the environment using the tracked example configuration, then run the service using the project's dependency and deployment instructions.

```bash
cd backend
```

> Backend environment variables, database migrations, and exact run commands can vary by configuration. Refer to the files in [`backend/`](./backend) and [`deploy/`](./deploy) before exposing the service publicly.

When running, the interactive API documentation is available at:

`https://YOUR_SERVER/api/docs`

### 3. Android printer node

Open the Android project in [`app/`](./app) with Android Studio.

- Use an Android device with USB Host / OTG support.
- Connect the USB printer using a compatible OTG adapter.
- Install and launch the Android app.
- Pair the device with your PocketPrinter backend.
- Keep the device connected and online while it processes remote jobs.

### 4. Web dashboard

The browser dashboard source is in [`frontend/src/`](./frontend/src). Review the frontend package scripts and environment configuration before starting a development server or building the production assets.

> [!NOTE]
> This README intentionally does not assume package scripts, default ports, database credentials, or environment variable names that may differ between deployments. Use the repository's current example files as the source of truth.

## ✦ API

All remote agent calls use `X-Device-Token`. Browser client calls use the short-lived client token as `Authorization: Bearer <token>`. WebSocket connections use short-lived scoped tickets instead of long-lived credentials.

| Capability | Method | Endpoint |
|:---|:---:|:---|
| Health | `GET` | `/health` |
| Readiness | `GET` | `/ready` |
| Browser connection | `POST` | `/api/connect` |
| Device status | `GET` | `/api/connect/device` |
| Browser WebSocket ticket | `POST` | `/api/connect/ws-ticket` |
| Create print job | `POST` | `/api/jobs` |
| List / detail jobs | `GET` | `/api/jobs`, `/api/jobs/{job_id}` |
| Cancel / retry / reconcile | `POST` | `/api/jobs/{job_id}/cancel`, `/retry`, `/reconcile` |
| Pair Android device | `POST` | `/api/devices/pair` |
| Agent heartbeat | `POST` | `/api/devices/{device_id}/heartbeat` |
| Claim next job | `GET` | `/api/device/jobs/next` |
| Download document | `GET` | `/api/device/jobs/{job_id}/download` |
| Renew lease | `POST` | `/api/device/jobs/{job_id}/lease/renew` |
| Agent progress | `POST` | `/api/device/jobs/{job_id}/progress` |
| Page event | `POST` | `/api/device/jobs/{job_id}/pages/events` |
| Complete / fail / cancel acknowledgement | `POST` | `/api/device/jobs/{job_id}/complete`, `/fail`, `/cancel/ack` |
| Device WebSocket | `WS` | `/ws/device/{device_id}?ticket=...` |
| User WebSocket | `WS` | `/ws/user/{user_id}?ticket=...` |

## ✦ Security

Security is built around scoped credentials and explicit device/job ownership.

- Never commit real `.env` files, database files, uploaded documents, signing keys, private certificates, or access tokens.
- Use tracked environment example files only as templates. Replace all placeholders in local ignored files.
- Keep release signing keys outside this repository.
- Remote Android connections require HTTPS. HTTP is accepted only for loopback development URLs.
- Android stores device credentials using Android Keystore-backed encrypted storage.
- Browser sessions are revocable and scoped to a paired device.
- Agent downloads require both a device token and an active job lease token.
- WebSocket tickets are short-lived and scoped to one device or user channel.
- Uploaded documents are checked for supported structure and stored with integrity metadata.

For vulnerability reports, see [SECURITY.md](./SECURITY.md).

## ✦ Compatibility

PocketPrinter is under active development. USB printer support depends on the printer's USB interfaces, command language, and Android device support. A printer being detected does not guarantee every model or print mode will work.

- [USB compatibility report](./USB_COMPATIBILITY_REPORT.md)
- [Phase 5 USB streaming notes](./PHASE5_USB_STREAMING.md)

When reporting compatibility, include the Android version, printer make/model, connection method, document type, and outcome. Do not attach private documents, credentials, or personal data.

## ✦ Contributing

Contributions, bug reports, and hardware compatibility feedback are welcome.

- [Contributing guide](./CONTRIBUTING.md)
- [Code of conduct](./CODE_OF_CONDUCT.md)
- [Open issues](https://github.com/madhav-manchanda/PocketPrinter/issues)
- [Open a pull request](https://github.com/madhav-manchanda/PocketPrinter/pulls)

## ✦ License

PocketPrinter is released under the [MIT License](./LICENSE). Third-party dependencies and assets may have separate license terms; consult their respective notices.

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=900&color=42D9A8&center=true&vCenter=true&repeat=true&width=720&height=38&lines=Keep+the+printer.;Free+it+from+the+cable.;PocketPrinter+%E2%80%94+print+without+the+network+printer." alt="Animated PocketPrinter closing line" />

<br/>

<a href="https://github.com/madhav-manchanda/PocketPrinter"><strong>★ Star the project on GitHub</strong></a>
<br/>
<sub>Built to make existing USB printers a little more useful.</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101820,50:1C9C88,100:42D9A8&height=110&section=footer" width="100%" alt="" />

</div>
