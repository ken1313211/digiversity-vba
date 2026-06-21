# Digiversity 2026 VBA

An instructor-led live quiz application for teaching VBA and Excel automation. It runs as a static browser application and uses Firebase Realtime Database for multiplayer synchronization.

## Run locally

Serve the repository using VS Code Live Server or another static HTTP server. On the host computer:

```text
http://127.0.0.1:5500/
```

For phones on the same Wi-Fi, use the computer's LAN address instead:

```text
http://<computer-ip>:5500/
```

Open the LAN URL on the host too, so generated QR codes use an address students can reach.

## Instructor access

- Password: `eyvba2026`
- Login is stored only for the current browser tab/session.
- This is a UI gate, not secure authentication.

## Main features

- Six-digit live room PINs and a QR code that opens the app
- Instructor lobby with connected participant list and kick controls
- Seven VBA learning modes
- Timed questions, pause/resume, skip, results, scoring, streaks, and leaderboards
- Quiz builder with samples, preview, ordering, images, editing, and deletion
- Player reactions
- Host and player synchronization controls
- Session history and accuracy metrics
- A CSV download control is present, but its export handler is not yet implemented
- Editable application title and subtitle synchronized through Firebase
- Local browser fallbacks for quiz and history storage

## VBA modes

- **Syntax Sprint:** multiple-choice VBA concepts and syntax
- **VBA Verdict:** valid/invalid or true/false decisions
- **Macro Sequencer:** arrange statements into execution order
- **Immediate Window:** enter an exact output, object, method, or keyword
- **Watch Window:** predict a numeric result
- **Developer Survey:** unscored opinion poll
- **Missing Line:** complete code using required VBA elements

## Firebase

The application currently uses:

- Project: `digiversity-vba`
- Realtime Database region: `asia-southeast1`
- CDN Firebase JavaScript SDK `10.8.0`
- Realtime Database and Storage initialization
- No Firebase Authentication

See [docs/PROJECT_REFERENCE.md](docs/PROJECT_REFERENCE.md) for the data model, state machine, scoring, security status, and reuse guidance.

## Current readiness

The classroom reliability layer now includes atomic nickname reservation, stable device identity, refresh recovery, per-connection presence, explicit leave cleanup, collision-safe PIN creation, narrow player subscriptions, stale-answer filtering, and idempotent scoring.

It is still not guaranteed production-safe for 40+ simultaneous students until a multi-client load test is completed. Firebase security rules, trusted scoring, remaining unsafe HTML rendering, and automated browser tests still require work.

QR links now prefill the six-digit PIN in the player join form.
