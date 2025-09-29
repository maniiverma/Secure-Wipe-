# SecureWipe Prototype

## Setup & Run

1. Create and activate Python virtual environment:
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   venv\Scripts\activate     # Windows

2. Install packages:
   pip install -r requirements.txt

3. Run the backend server:
   uvicorn backend.main:app --reload

4. Serve frontend (e.g., `python -m http.server` in frontend folder) or open index.html with a local HTTP server.

---

## Safety Disclaimers

- This prototype performs *simulated* wipe operations by default. No real data is erased.
- Real destructive erase code exists only as commented stubs.
- Only enable real erase manually for authorized testing on sacrificial devices.
- Follow NIST SP 800-88 for secure wipe standards.

---

## Developer Notes

- See backend/real_wipe_stubs.py for integration of real erase commands.
- Use multi-step confirmations and privilege elevation before enabling.

---

## Investor Pitch & Demo

- See docs/investor_pitch.md and docs/demo_script.md for talking points and scripted walkthrough.
