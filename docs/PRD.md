# GeoVerify — Product Requirements Document

**Version:** 0.2  
**Status:** Initial documentation baseline  
**Product type:** Location sharing and attendance verification

## 1. Product overview

GeoVerify is an application system for sharing and verifying location-based attendance submissions between a sender(like employee) device and a receiver(like HR) device through a shared relay server.

The system is intended to let anyone share where they are and could serve as an attendance record without requiring a conventional employee account login. Device pairing, local biometric verification, GPS capture, timestamps, and end-to-end encryption form the main trust and submission workflow.

## 2. System components

### 2.1 Receiver Features
- Register the sender that could be employee personal information and biometric information locally.
- Generate pairing codes associated with the Receiver/Sender device.
- View pairing-code status, including use by the intended or an incorrect recipient and expiration.
- Cancel or remove incorrect/expired pairing attempts and manage paired-device details.
- Receive submissions from registered paired devices.
- Decrypt and verify received records locally.
- View, filter, and print received records.
- Backup record with encryption using the encryption key based on the recipient of the backup.
- Restore a backup using the stored encryption key/device unique information.
- Export a human readable format report and download or send as attached in email in the form of image.

### 2.2 Sender Features
- Enter the other device-generated pairing code and manage paired-device details. Could also be the one to generate the pairing code and the receiver will process it.
- Select a paired reciever device and initiate a location submission.
- Request local biometric verification before submission.
- Capture location and attendance information.
- Keep sent/captured records locally.
- View, filter, and print received records.
- Backup record with encryption using the encryption key based on the recipient of the backup.
- Restore a backup using the stored encryption key/device unique information.
- Export a human readable format report and download or send as attached in email in the form of image.

### 2.3 Shared Server
- Relay encrypted submissions between paired devices.
- Retain encrypted submissions for five minutes or as what define in the server.
- Automatically erase submissions when the retention period expires.
- Avoid becoming a repository for plaintext attendance or biometric data.
- Pairing information will also automatically expire and deleted after a period of time.

## 3. Core requirements

### 3.1 Local biometric registration and verification
Biometric registration and verification are performed on the reciever device. The design must use protected biometric templates or proofs rather than transmitting raw biometric samples or treating an ordinary hash as a biometric protection mechanism.

### 3.2 Device pairing
- Receiver creates a pairing code associated with its device.
- The sender enters the code in the Application at sender’s device.
- The pairing record is updated with the sender device's unique information and marked as paired.
- Receiver can identify incorrect or expired pairing attempts and cancel/remove them.
- Pairing establishes a device relationship; it is not, by itself, sender authentication.
- and vice versa. The Sender could also be the one to generate the code and so on…

### 3.3 End-to-end encryption
- Paired devices prepare encryption material locally.
- Private key material remains on the paired devices.
- The encryption material could be changed. Once changed, if there is any stored encrypted record, it will automatically decrypt using the old key before it will be deleted and re encrypt using the new encryption.
- The shared server receives and temporarily stores encrypted submissions only.
- The implementation must use an established, publicly reviewed encryption technique; GeoVerify must not invent a custom cryptographic algorithm.
- Exact cryptographic algorithms, key derivation, exchange, authentication, and lifecycle requirements remain subject to the approved encryption specification and security review.

### 3.4 Location submission
The sender selects a paired receiver device, chooses **Send My Location**, completes local biometric verification, and submits an encrypted record containing the required location, device, sender, and time information.

### 3.5 Relay and receipt
- The Sender sends the encrypted submission to shared storage.
- Shared storage retains it within the configured time and automatically deletes it afterward.
- The receiver device periodically refreshes and captures submissions from registered paired devices.
- The receiver device decrypts and verifies the submission locally, then stores the record locally.
- The sender device should remain active/available during the relay window so the handoff can complete. If the relay window is missed, the sender must resend.

### 3.6 Timestamp model
The system must distinguish:
1. Capture timestamp — when the location/attendance information was captured.
2. Submission timestamp — when the sender device sent the encrypted submission.
3. Server-storage timestamp — when the shared server stored the encrypted submission.
4. Reciver-receipt timestamp — when the receiver device received the submission.
5. Backup timestamp - when the record is being backup. It will recognize and record multiple instance.
6. Restore timestamp - when the record is being restore. It will recognize and record multiple instance.
7. Export timestamp - when the record is being exported. It will just appear in the downloaded printout or attached image in the email draft.

### 3.7 Record management
Sender-side record management:
- View sent/captured records.
- Filter records by device, recipient/sender, and applicable date/pairing criteria.
- Print and export records.
- Create partial backups by device, pairing, or date.
- Create full backups.
- Restore backups using append or overwrite behavior.

Reciever-side record management:
- View records received from paired devices.
- Verify biometric and device information against locally registered information.
- Filter and print records.
- Review the separate timestamps.

## 4. Quality and security principles

- Offline-first behavior and local record availability.
- End-to-end encryption between paired endpoints.
- Minimal server-side retention and no plaintext server processing.
- Local biometric processing using protected biometric material.
- Clear separation between device pairing and sender identity verification.
- Explicit handling of device loss, pairing revocation, key rotation/recovery, and failed/expired relay submissions in the detailed security design.

## 5. Out of scope for this baseline

The following implementation details are not fully specified by this PRD baseline and require separate design decisions:
- Exact cryptographic algorithms and protocol profile.
- Exact biometric protection and matching implementation.
- Pairing-code entropy, expiration duration, rate limits, and abuse controls.
- Detailed API contracts and payload schema.
- Device replacement, revocation, key rotation, and recovery procedures.
- Deployment topology, operational monitoring, and service-level targets.

## 6. Acceptance direction

A future implementation should demonstrate that:
- A sender can pair with a receiver device using a receiver-generated code or vice versa.  
- A location submission requires the intended local biometric verification step.
- The server can relay ciphertext without receiving plaintext attendance data.
- Encrypted relay data expires after five minutes or as what is securely configured in the server.
- The receiver device can retrieve, decrypt, verify, and locally store a valid submission.
- The record preserves all the timestamp types.
- Backup, restore, export, filtering, and printing workflows operate as specified.

---
This document records the current product baseline. Where a detailed design is not yet available, it is intentionally marked as unresolved rather than inferred.
