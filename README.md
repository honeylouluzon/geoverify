# GeoVerify

**Secure, offline-first location verification and attendance system.**

GeoVerify is designed to let sender that could be employees share location-based attendance submissions with an authorized receiver(like HR) device without requiring a conventional sender account login. The system uses device pairing, locally stored biometric verification material, GPS capture, timestamps, and end-to-end encrypted submissions.

**[Preview the App Here](https://honeylouluzon.github.io/geoverify/web)**

> **Project status:** Documentation and architecture foundation. This repository does not yet contain a production application or a validated cryptographic implementation.

## Project Goals

- Allow a person to submit a location-based attendance record to a paired receiver device.
- Support offline-first capture and local record management.
- Use device pairing to establish which devices may exchange records; pairing is not sender authentication.
- Perform biometric verification locally using protected templates or proofs, not raw biometric samples or ordinary unsalted hashes.
- Encrypt submissions end-to-end so the shared server acts only as temporary relay storage.
- Preserve distinct capture, submission, server-storage, and receiver-receipt timestamps.
- Support record review, filtering, printing, export, backup, and restore.

## System Overview

GeoVerify has three primary components:

1. **Receiver Features** — performs local biometric enrollment/verification, creates pairing codes or be the one to process the pairing with the other device generated pairing code, manages paired devices, receives and verifies submissions, and stores received records locally.
2. **Employee Application** — creates pairing codes or be the one to process the pairing with the other device generated pairing code, manage pairings, captures location and attendance details, and sends encrypted submissions.
3. **Shared Server** — relays encrypted submissions and retains them for a period of time before automatic deletion.

### System Flow

![GeoVerify system flow](docs/diagrams/system-flow.svg)

See [System Flow](docs/architecture/system-flow.md) for the documented process.

### Encryption Flow

![GeoVerify encryption flow](docs/diagrams/encryption-flow.svg)

See [Encryption Flow](docs/security/encryption-flow.md) for the source-derived steps and notation.

### UI Base Structure Idea
<div align="center">

  <h3>Sketch Preview</h3>

  <div style="
    width: 100%;
    max-width: 750px;
    height: 500px;
    overflow: auto;
    border: 1px solid #ccc;
    border-radius: 8px;
  ">
    <iframe
      src="./docs/diagrams/(GeoVerify)Initial UI Idea.pdf"
      width="100%"
      height="100%"
      style="border: none;"
      title="PDF Preview">
    </iframe>
  </div>

  <p>
    <a href="./docs/diagrams/(GeoVerify)Initial UI Idea.pdf" target="_blank">
      Open or Download Full PDF
    </a>
  </p>

</div>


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

## Contributing

Contributions are welcome! GeoVerify is an open project, and we appreciate
ideas, feedback, bug reports, documentation improvements, and code contributions.

Before contributing:

1. Check existing issues and discussions to avoid duplicate work.
2. Open an issue to discuss major changes before implementation.
3. Keep contributions consistent with the project's architecture,
   security principles, and development guidelines.
4. Provide clear descriptions and testing details when submitting changes.
5. Submit changes through a Pull Request.

For security-related vulnerabilities, please avoid publishing sensitive
details in public issues. Use the project's designated private reporting
channel once available.

By contributing, you agree that your contributions will be distributed
under the project's applicable license.

We appreciate every contribution!

## MIT License

Copyright (c) 2026 GeoVerify Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
