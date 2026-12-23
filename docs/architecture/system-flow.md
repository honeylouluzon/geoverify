# GeoVerify System Flow

This page documents the product workflow across the HR Application, Employee Application, and Shared Server.

## 1. Local employee registration
1. The employee enters the required person information in the Employee Application.
2. The employee registers biometric information locally on that device.
3. Biometric material is protected and retained locally; raw samples are not part of the server relay payload.

## 2. HR device pairing
1. HR generates a pairing code associated with the HR device.
2. The HR Application displays pairing status.
3. The employee enters the pairing code in the Employee Application.
4. The Employee Application submits the pairing request.
5. The pairing record is updated with the employee device's unique information and marked as paired.
6. HR can cancel/remove an incorrect recipient or expired pairing attempt, or manage the resulting paired-device details.
7. The employee can view and manage the paired-device details.

**Important:** Pairing establishes a device relationship. It is not employee authentication.

## 3. Encryption setup
1. The paired devices prepare encryption material according to the encryption flow.
2. The corresponding key material is stored locally on each paired device.
3. Private key material remains on the endpoints.

See [Encryption Flow](../security/encryption-flow.md).

## 4. Employee location submission
1. The employee selects the intended paired HR device.
2. The employee selects **Send My Location**.
3. The Employee Application requests local biometric verification.
4. After the required local verification, the app captures the attendance/location information.
5. The app prepares and encrypts the submission using the locally stored encryption material.
6. The app sends the ciphertext to Shared Server storage and records the local submission.

## 5. Shared Server relay
1. Shared Server receives and stores the encrypted submission.
2. The encrypted submission is retained for five minutes.
3. Shared Server automatically erases the submission when the retention period expires.
4. Shared Server does not decrypt the payload.

## 6. HR receipt and verification
1. The HR Application refreshes at an interval.
2. It checks for submissions addressed to the HR device from registered paired devices.
3. It retrieves the encrypted submission during the relay retention window.
4. It decrypts locally using the paired-device encryption material.
5. It verifies the relevant biometric and device information against locally registered information.
6. It stores the received plaintext record in HR local storage.
7. It records the HR-device receipt timestamp.

If the HR device does not retrieve the encrypted submission before the five-minute retention period ends, the employee must submit again.

## 7. Timestamp fields

Keep these timestamps distinct:
- Capture time
- Employee submission/sent time
- Shared Server storage time
- HR device receipt time

## 8. Record management

Employee-side functions include viewing, filtering, printing, exporting, partial backup (by device, pairing, or date), full backup, and restore (append or overwrite).

HR-side functions include viewing and filtering received records, local verification, and printing.
