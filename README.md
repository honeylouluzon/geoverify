# GeoVerify

**Secure, offline-first location verification and attendance system.**

GeoVerify is designed to let employees share location-based attendance submissions with an authorized HR device without requiring a conventional employee account login. The system uses device pairing, locally stored biometric verification material, GPS capture, timestamps, and end-to-end encrypted submissions.

> **Project status:** Documentation and architecture foundation. This repository does not yet contain a production application or a validated cryptographic implementation.

## Project goals

- Allow an employee to submit a location-based attendance record to a paired HR device.
- Support offline-first capture and local record management.
- Use device pairing to establish which devices may exchange records; pairing is not employee authentication.
- Perform biometric verification locally using protected templates or proofs, not raw biometric samples or ordinary unsalted hashes.
- Encrypt submissions end-to-end so the shared server acts only as temporary relay storage.
- Preserve distinct capture, submission, server-storage, and HR-receipt timestamps.
- Support record review, filtering, printing, export, backup, and restore.

## System overview

GeoVerify has three primary components:

1. **HR Application** — creates pairing codes, manages paired devices, receives and verifies submissions, and stores received records locally.
2. **Employee Application** — performs local biometric enrollment/verification, pairs with an HR device, captures location and attendance details, and sends encrypted submissions.
3. **Shared Server** — relays encrypted submissions and retains them for a maximum of five minutes before automatic deletion.

### System flow

![GeoVerify system flow](docs/diagrams/system-flow.svg)

See [System Flow](docs/architecture/system-flow.md) for the documented process.

### Encryption flow

![GeoVerify encryption flow](docs/diagrams/encryption-flow.svg)

See [Encryption Flow](docs/security/encryption-flow.md) for the source-derived steps and notation.

## Core workflows

### 1. Local biometric registration

The employee registers biometric information on the employee device alongside the required person information. Biometric samples are not intended to be transmitted to the shared server.

### 2. Device pairing

- HR generates a pairing code associated with its device.
- The employee enters the code in the Employee Application.
- The pairing process records the employee device's unique information and marks the devices as paired.
- HR can inspect, cancel, or remove incorrect/expired pairing attempts and manage paired-device details.
- Pairing establishes a device relationship; it does not, by itself, prove an employee's identity.

### 3. Encryption setup

The paired devices prepare and store the encryption material locally, following the documented encryption flow. Private key material must remain on the paired devices.

The symbols in the source diagram are defined as follows:

- `*` means processing the generated encryption code using the device's unique information to produce the stored encryption key.
- `/` means reversing that processing using the stored encryption key and device's unique information to recover the generated encryption code.

These symbols describe the design's processing notation. They do not specify a particular cryptographic primitive or literal arithmetic implementation. The exact algorithms, key derivation, key exchange, authentication, and lifecycle rules must be specified and security-reviewed before implementation.

### 4. Location submission

The employee selects a paired HR device and initiates **Send My Location**. The app requests local biometric verification and prepares an encrypted submission containing the attendance and location information required by the product design.

The record model distinguishes:

- Capture timestamp
- Submission/sent timestamp
- Shared-server storage timestamp
- HR-device receipt timestamp

### 5. Relay and receipt

The shared server stores only the encrypted submission for up to five minutes and automatically deletes it when the retention period expires. The HR device periodically refreshes, retrieves submissions for registered paired devices, decrypts them locally, verifies the relevant biometric/device information, and stores the received record locally.

The employee app should remain available during the relay window so the submission can be completed reliably. If the relay window is missed, the employee must submit again.

## Data and record management

The Employee Application is expected to support:
- Viewing sent/captured records.
- Filtering by paired device, recipient, sender, and date as applicable.
- Printing records.
- Partial backup scoped by device, pairing, or date.
- Full backup and restore, with append and overwrite options.
- Export of records.

The HR Application is expected to support:
- Viewing received records for paired devices.
- Local verification against the device's registered biometric and device information.
- Filtering and printing received records.
- Reviewing the separate timestamps associated with each submission.

## Security principles and boundaries

- No custom cryptographic algorithm should be invented for GeoVerify.
- Use established, publicly reviewed cryptographic techniques selected during the security design phase.
- Keep private keys and decryption operations on the paired endpoints.
- Do not store raw biometric samples or ordinary hashes as substitutes for protected biometric templates/proofs.
- Treat device pairing and employee identity verification as separate concerns.
- Minimize server-side data: encrypted relay payloads only, with the documented five-minute retention limit.
- Define secure key generation, derivation, storage, rotation, revocation, recovery, and device-loss behavior before production.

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
