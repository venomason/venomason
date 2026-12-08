# Amir Khodabakhsh

Founder of NeuralDraft LLC, based in California.

I'm a developer building [ParkingBreaker](https://github.com/venomason/ParkingBreaker), software that helps drivers prepare a mailed parking-ticket appeal. I use AI to build quickly, and I focus on testing the parts that are costly to get wrong: service outages, retries that could create duplicates, and whether the person using the app knows what to do next.

## ParkingBreaker

ParkingBreaker helps drivers prepare a mailed parking-ticket appeal when the issuing agency's filing rules can be verified. The driver uploads both sides of the ticket, confirms the ticket facts, writes their own statement, and reviews the exact packet before it goes to print. The project is currently a [public preview](https://parkingbreaker.com); paid intake is closed.

How an appeal moves through the system:

1. **Ticket reading.** The driver uploads photos of both sides of the ticket. Configurable OCR providers transcribe the ticket, with an optional secondary reader for escalation, and the driver confirms the facts.
2. **Verification.** A FastAPI backend checks the issuer, appeal stage, deadline and mailing instructions against official sources. If permission is missing or instructions are unresolved, checkout stops before any card hold, and the driver is shown the next step.
3. **Exact approval.** When the case is verified and feasible for mail, Stripe authorizes a card hold, and the driver approves the exact PDF and envelope. Any later change requires a fresh approval.
4. **Mailing and reconciliation.** A background worker submits the approved packet to Lob. After a timeout or restart, it reconciles the original authorization and print request using provider evidence and the same case references, so operations are not duplicated.

## Tech stack

- **Backend:** Python, FastAPI, SQLite
- **Frontend:** Next.js, React, TypeScript
- **Integrations:** Stripe (payments), Lob (print and mail), multiple AI/OCR model providers with role-based routing
- **Infrastructure and quality:** Docker, Google Cloud Build, Playwright, pytest, mypy, Ruff

## Repositories

- [ParkingBreaker](https://github.com/venomason/ParkingBreaker): the main project, described above.
