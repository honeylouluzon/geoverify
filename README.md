# GeoVerify

**Secure, offline-first location verification and attendance system.**

GeoVerify is designed to let sender that could be employees share location-based attendance submissions with an authorized receiver(like HR) device without requiring a conventional sender account login. The system uses device pairing, locally stored biometric verification material, GPS capture, timestamps, and end-to-end encrypted submissions.

> **Project status:** Documentation and architecture foundation. This repository does not yet contain a production application or a validated cryptographic implementation.

## Project goals

- Allow a person to submit a location-based attendance record to a paired receiver device.
- Support offline-first capture and local record management.
- Use device pairing to establish which devices may exchange records; pairing is not sender authentication.
- Perform biometric verification locally using protected templates or proofs, not raw biometric samples or ordinary unsalted hashes.
- Encrypt submissions end-to-end so the shared server acts only as temporary relay storage.
- Preserve distinct capture, submission, server-storage, and receiver-receipt timestamps.
- Support record review, filtering, printing, export, backup, and restore.

## System overview

GeoVerify has three primary components:

1. **Receiver Features** — performs local biometric enrollment/verification, creates pairing codes or be the one to process the pairing with the other device generated pairing code, manages paired devices, receives and verifies submissions, and stores received records locally.
2. **Employee Application** — creates pairing codes or be the one to process the pairing with the other device generated pairing code, manage pairings, captures location and attendance details, and sends encrypted submissions.
3. **Shared Server** — relays encrypted submissions and retains them for a period of time before automatic deletion.

### System flow

![GeoVerify system flow](docs/diagrams/system-flow.svg)

See [System Flow](docs/architecture/system-flow.md) for the documented process.

### Encryption flow

![GeoVerify encryption flow](docs/diagrams/encryption-flow.svg)

See [Encryption Flow](docs/security/encryption-flow.md) for the source-derived steps and notation.

## Repository structure

```text
geoverify/
├── README.md
└── docs/
    ├── PRD.md
    ├── architecture/
    │   └── system-flow.md
    ├── diagrams/
    │   ├── system-flow.svg
    │   └── encryption-flow.png
    └── security/
        └── encryption-flow.md
```

## Documentation

- [Product Requirements Document](docs/PRD.md)
- [System Flow](docs/architecture/system-flow.md)
- [Encryption Flow](docs/security/encryption-flow.md)

## Development status

This repository is the documentation and architecture baseline. Implementation choices, API contracts, data schemas, threat model, cryptographic profile, and test strategy remain to be defined and reviewed.

## License

No license has been assigned yet. All rights are reserved unless and until a license is added.
