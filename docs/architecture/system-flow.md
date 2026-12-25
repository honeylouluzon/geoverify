# GeoVerify System Flow

This page documents the product workflow across the Receiver Device, Sender Device, and Shared Storage/DB.

## 1. Employee/Sender registration
1. The HR/receiver enters the required sender personal information in the Application at receiver/HR device.
2. The employee/sender registers its biometric information locally on the receiver/HR device.
3. Biometric material is protected and retained locally; raw samples are not part of the server relay payload.

## 2. HR/receiver device pairing
1. HR/receiver generates a pairing QR code associated with the HR/receiver device. This QR code already contain the encryption code to be process as encryption key that will be immediately used to encrypt the pairing details in shared storage/server. Therefore, it is strictly adviced that the pairing should be perform face to face or device to device only and not being copied and transmitted through other devices.
2. The Application at HR/receiver device displays the QR Code in pending pairing status.
3. The employee/sender capture the pairing code in the Application at the employee/sender device.
4. The Application in the employee/sender device submits the pairing confirmation.
5. The pairing record is updated with the employee device's encrypted unique information and marked as paired. The record in shared DB/storage will automatically deleted once both device capture the information.  
6. HR/receiver can cancel/remove an incorrect recipient or expired pairing attempt, or manage the resulting paired-device details.
7. The employee/sender can also view and manage the paired-device details.  
  
## 3. Encryption setup
1. The paired devices prepare encryption material according to the encryption flow.
2. The corresponding key material is stored locally on each paired device.
3. Private key material remains on the endpoints.

See [Encryption Flow](../security/encryption-flow.md).

## 4. Employee/Sender location submission
1. The employee/sender selects **Send My Location**.
2. The employee/sender selects the intended paired HR/receiver device. Multiple recipients through checkbox or group recipient is allowed in one transaction.
4. The Application in employee/sender device requests local biometric verification.
5. After the required local biometric verification, the app captures the attendance/location information and other informations define in your template.
6. The app prepares and encrypts the submission using the locally stored encryption material.
7. The app sends the ciphertext to Shared Server storage and records the local submission.

## 5. Shared Server relay
1. Shared Server receives and stores the encrypted submission.
2. The encrypted submission is retained for five minutes or as what define in the configuration.
3. Shared Server automatically erases the submission when the retention period expires.
4. Shared Server does not decrypt the payload and no record in any encryption/decryption materials.

## 6. HR/Receiver receipt and verification
1. The Application in the HR/receiver device refreshes at an interval. Refresh means automatically scan new record in the shared server/storage securely.
2. It checks for submissions addressed to the HR/receiver device from registered paired devices.
3. It retrieves the encrypted submission during the relay retention window.
4. It decrypts locally using the paired-device encryption material.
5. It stores the received plaintext record in HR local storage.
6. It has a feature to verify the relevant biometric and device information against locally registered information.
8. It records the HR/receiver device receipt timestamp.

If the HR/receiver device does not retrieve the encrypted submission before the five-minute retention period ends, the employee must submit again.

## 7. Timestamp fields

Keep these timestamps distinct:
- Capture time
- Employee/sender submission/sent time
- Shared Server storage time
- HR/receiver device receipt time
- Backup time (recognize multiple instances)
- Restore time (recognize multiple instances)
- Export time just appear in the human readable printout of the record.

## 8. Record management
Application users have this capabilities:   
* View submitted attendance records.
* Filter records by employee, device, sender, or recipient.
* Verify biometric and device information.
* Review attendance timestamps.
* Print attendance records.
* Export attendance records is not readable for restoration. It is formatted for human readability could be downloaded or send and attach to an email draft as image.
* Perform partial backups by device, pairing, or date.
* Perform full backups.
* Restore backups using append or overwrite operations.
* Backup and Restore Process, capture the backup and restore time and attach to each record each transaction.
* In Backup Process, it includes asking whether it restore in same device or in paired devices to know what encryption key to use.
* Backup is always encrypted.
* Date/Time used always include time zone.
* Record is design to be always persistent locally even under or after software updates.
* Logs in the shared DB/Storage will be automatically deleted within the configured duration, while pairing information will also be automatically deleted whenever both device capture the changes information.
