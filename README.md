# RAKSHAK-EDR

RAKSHAK-EDR is an educational Endpoint Detection and Response dashboard built with Flask. It simulates a SOC-style monitoring workflow with role-based login, live threat logs, host telemetry, incident actions, CSV export, and an optional Scapy-based packet detector.

This project is intended for cybersecurity learning, academic demos, and full-stack practice. It is not a production EDR.

## Features

- Multi-role login with RBAC permissions
- SOC dashboard with packet and threat counters
- Simulated threat generation for demo usage
- Optional live packet sniffing with Scapy
- Threat log database backed by SQLite
- Host telemetry for IP, MAC, OS, CPU, RAM, disk, and uptime
- AI-style threat assessment text and recommendations
- Incident actions: investigate, block, quarantine, resolve, ignore
- CSV export for threat logs
- Cybersecurity-themed HTML, CSS, and JavaScript UI

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| Database | SQLite, Flask-SQLAlchemy |
| Detection | Scapy, simulated threat engine |
| Telemetry | psutil |
| Frontend | HTML, CSS, JavaScript |

## Quick Start

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd RAKSHAK-EDR
```

### 2. Create a virtual environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create your own local environment values from the sample file:

```bash
copy .env.example .env
```

On Linux/macOS:

```bash
cp .env.example .env
```

At minimum, set a strong `SECRET_KEY` before sharing or deploying the project. The app can run without it for local demos, but it will use a temporary development key.

The app reads simple `KEY=value` entries from `.env` automatically.

### 5. Run the app

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Default Demo Users

| Role | Username | Password |
| --- | --- | --- |
| SOC Admin | `admin` | `admin123` |
| Analyst | `analyst` | `analyst123` |
| Cisco Engineer | `cisco` | `cisco123` |
| Viewer | `viewer` | `viewer123` |

These credentials are for demo use only. Change them before using this outside a local learning environment.

## Optional Packet Sniffing

The dashboard works in simulation mode by default. For real packet sniffing:

Windows:

1. Install Npcap from https://npcap.com/
2. Run the terminal as Administrator.
3. Start the app with `python app.py`.

Linux/macOS:

```bash
sudo python app.py
```

If Scapy or packet capture permissions are unavailable, RAKSHAK-EDR continues running with simulated events.

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `SECRET_KEY` | temporary random key | Flask session signing key |
| `DATABASE_URL` | `sqlite:///rakshak.db` | SQLAlchemy database URL |
| `FLASK_DEBUG` | `false` | Set to `true` for Flask debug mode |
| `PORT` | `5000` | Local server port |

## Project Structure

```text
RAKSHAK-EDR/
|-- app.py
|-- auth.py
|-- roles.py
|-- host_monitor.py
|-- detector.py
|-- database.py
|-- requirements.txt
|-- README.md
|-- .env.example
|-- .gitignore
|-- static/
|   |-- style.css
|   `-- script.js
|-- templates/
|   |-- index.html
|   `-- dashboard.html
|-- logs/
|   `-- README.txt
`-- instance/
    `-- rakshak.db  (generated locally)
```

## GitHub Notes

The repository includes a `.gitignore` so local files such as virtual environments, `__pycache__`, SQLite databases, `.env`, and generated logs are not committed.

Before pushing, verify what will be committed:

```bash
git status
git add .
git status
git commit -m "Prepare project for GitHub"
git push
```

If `instance/rakshak.db` or `__pycache__` was already tracked before `.gitignore` was added, remove it from Git tracking without deleting your local copy:

```bash
git rm --cached instance/rakshak.db
git rm -r --cached __pycache__
```

## License

Educational / academic use.
