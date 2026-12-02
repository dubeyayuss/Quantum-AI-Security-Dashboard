# Project Context

## Architecture and files

- `app.py` is a single-file Streamlit app with four components: `EntropyManager`, `AuthGuard`, `QKDSimulator`, and `DashboardApp`.
- `requirements.txt` pins Streamlit, pyserial, Plotly, pandas, and cryptography. `quantum_env/` is the local virtual environment.
- `passwords.txt` supplies the login-page brute-force demonstration. `system_debug.log` is generated at runtime and shown in the sidebar.
- `debug_serial.py` is an optional standalone COM5 serial-port check. `setup_project.bat` and `setup_project.sh` create the environment and install dependencies. `.gitignore` excludes environments, secrets, caches, and logs.

## Streamlit interface

- The sidebar contains hardware and AI status indicators, a Dark/Light theme control, System Reset, and recent execution logs.
- The login portal provides credential entry and a brute-force simulation.
- The authenticated workspace contains the live entropy chart and seed, plus Secure Chat and Quantum Banking tabs.
- Secure Chat provides the Eve toggle, Alice/Bob message controls, BB84 results, a QBER gauge, protocol log, and encrypted-traffic chart. Quantum Banking provides a sanitized transaction form.

## Core behavior and invariants

- Entropy uses serial data from fixed port COM5 when available; otherwise the dashboard generates simulated noise and keys via its fallback path.
- `QKDSimulator` creates random Alice/Bob bits and bases, marks basis matches for retention, and generates a QBER value (0.02–0.15 without Eve; 25–50 with Eve). The app encrypts/decrypts chat messages with Fernet and flags compromised channels when Eve is enabled.
- `AuthGuard` validates the demo login, locks after more than five failures within two seconds, and rejects configured SQL-injection patterns in login and recipient inputs.
- The AI Sentinel is currently a static `ACTIVE` UI placeholder; no AI detection engine is implemented.
- Session state preserves the entropy manager, login state, messages, QBER/traffic histories, Eve toggle, and current key. System Reset clears session state.
- Keep entropy generation/fallback, authentication and sanitization, BB84/QBER calculations, encryption, and session-state transitions unchanged when making UI-only changes.
