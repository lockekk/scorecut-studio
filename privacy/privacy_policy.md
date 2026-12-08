# Privacy Policy — ScoreCut Studio

**Last updated: 2026-12-08**

## Summary

ScoreCut Studio is a music-notation capture and cleanup app. Your imported media, captured frames, edited pages, exported PDFs, audio files, and project files stay on your device, in folders you choose, and — on iPhone, iPad, and Mac with **Sync via iCloud** on — in your own iCloud account. They are never sent to ScoreCut servers.

ScoreCut Studio uses optional account, purchase, desktop-pairing, and cloud shared-configuration services. These services collect the limited data needed to sign in, record your Pro purchase, unlock paid features across your devices, and, only if you enable it, upload shared video-configuration JSON that can help other users process the same video.

ScoreCut Studio does not use advertising, third-party ad SDKs, or cross-app tracking.

## Who we are

ScoreCut Studio is developed by Locke Huang, an individual based in New Zealand.

Contact: **scorecutstudio@gmail.com**

## What we collect

### Media and project content

The following stays on your device or in folders you explicitly choose:

- Sheet music images, video files, and audio files you import or capture
- OCR-extracted text from your sheet music
- Project files, edit history, and preferences
- Captured frames, exported pages, and saved PDFs

ScoreCut Studio does not upload your source videos, source images, audio files, exported PDFs, captured frame images, or page images to ScoreCut servers as part of normal processing.

### Sync via iCloud (iPhone, iPad, Mac)

When **Sync via iCloud** is on (it is on by default and can be turned off in Preferences), ScoreCut Studio copies the files in its workspace folder — score images, PDFs, audio, and your Score Play library, notes and markings — between your devices through the private CloudKit database of your own iCloud account. Videos and zip files are not synced. This data is stored by Apple under Apple's iCloud terms and privacy policy; it is private to your iCloud account and the developer cannot read it.

### Mirroring between your devices

Score Play's **Mirror** shows the score you are reading on your other devices on the same local network. The devices find each other on that network and send the score directly to one another; nothing goes through ScoreCut servers.

### Account and purchase data

If you sign in, buy Pro, restore purchases, pair a desktop, or manage your account, ScoreCut Studio may process:

- Your sign-in identifier and basic profile, such as email address, name (when your Apple or Google account shares it at sign-in), Sign in with Apple identifier, Google sign-in identifier, and Firebase user ID
- Purchase status (whether your account has Pro), product identifier, refund state, and related purchase-event metadata from RevenueCat, Apple, and Google Play
- Desktop-pairing metadata, such as a generated install ID, operating system, hostname, pairing time, last-seen time, and revocation status
- Device/account trial evidence used only to enforce the free trial — an Apple DeviceCheck token on iOS, a signed trial receipt, a hardware identifier on macOS and Android (stored only as a salted hash), and hashed account-identity claims. These are processed for fraud and abuse prevention and are not used for advertising or cross-app tracking.
- Account-deletion requests and related operational logs

This data is used for app functionality: authentication, Pro entitlement, purchase restore, desktop unlock, fraud and abuse prevention, support, and account deletion.

### Optional shared video configurations

If you enable **Share configs to the cloud**, ScoreCut Studio may upload shared video-configuration JSON to Firebase/Google Cloud. This feature is optional. Local shared-config import/export can still work without cloud sharing.

Shared configuration JSON may include:

- A source-video fingerprint and basic video metadata, such as filename, duration, file size, format, resolution, and frame rate
- Capture and extraction settings, such as crop regions, highlight-removal settings, capture intervals, and layout settings
- Review decisions, such as frame timestamps, kept or removed zones, barline positions, OCR bar-number values, OCR bounding boxes, and page settings
- Submission metadata, endorsement counts, flag/report records, rate-limit counters, moderation metadata, and the Firebase user ID that submitted or interacted with the config

Shared configuration JSON is intended to contain replay metadata only. It is not intended to include raw video, raw score images, raw audio, exported PDFs, absolute source-file paths, cache directories, or project names.

Cloud shared configurations may be visible to other signed-in users who open a matching video, and may be used to rank, recommend, moderate, or remove shared configs.

## Permissions

ScoreCut Studio requests the following permissions, used solely for the features described:

- **Camera** — to scan sheet music into Score Play, and to scan the QR codes your other devices show to pair or mirror them. Camera images are processed on-device only. On Android, the document scanner is provided by Google Play services and also runs on the device.
- **Photo Library** — to let you import sheet-music images and select QR-code images you have saved. ScoreCut Studio adds an image to your photo library only when you choose **Save Image** when sharing a page.
- **Local Network** — to find your other devices for Mirror, as described above.
- **Files** — to let you choose where to save exported pages and to import files you select. We only access files you explicitly pick.
- **Microphone** (iPhone, iPad, and Mac) — to record you playing along with a track in Score Play, only after you tap the record button. Recordings are saved with the score on your device and, with **Sync via iCloud** on, in your iCloud account. They are never sent to ScoreCut servers.

## Where data is stored

Local app data is stored in storage your operating system manages for the app, either inside the app's private container or in folders you explicitly choose using the file picker.

With **Sync via iCloud** on, the workspace is also stored in your iCloud account's private CloudKit database, as described above.

Account, purchase, desktop-pairing, and optional shared-configuration data is stored using Firebase and Google Cloud services. Purchase events are processed through RevenueCat. Apple processes App Store purchases and Sign in with Apple under Apple's privacy policy. Google processes Google sign-in and, on Android, Google Play purchases under Google's privacy policy.

## Third-party services

ScoreCut Studio uses:

- **Firebase / Google Cloud** — authentication, Firestore, Cloud Functions, Cloud Storage, and desktop-pairing support
- **RevenueCat** — purchase receipt and entitlement processing
- **Apple App Store / StoreKit / Sign in with Apple / DeviceCheck** — purchases and restore purchases on iPhone and iPad, Apple sign-in, and per-device free-trial abuse prevention
- **Apple iCloud (CloudKit)** — Sync via iCloud between your own Apple devices
- **Google ML Kit** (Android) — on-device text recognition and document scanning
- **Google Play / Google Play Billing** — purchases and restore purchases on Android
- **Google Sign-In** — optional Google account sign-in

These services are used for app functionality. ScoreCut Studio does not use third-party advertising or tracking services.

## Children's privacy

ScoreCut Studio does not knowingly collect personal information from children under 13. The app is suitable for general audiences and does not contain advertising or tracking.

## Account deletion and data requests

You can delete your account from inside the app. Account deletion removes your Firebase account data used by ScoreCut Studio, including Pro-entitlement records, desktop-pairing records, and account-trial records, and also requests deletion of your RevenueCat customer record. To prevent repeated free-trial abuse, ScoreCut may retain server-only hashed trial claims that are not readable by app clients and are used only to decide future trial eligibility. Deleting your ScoreCut account doesn't refund a purchase; refunds are handled by Apple (App Store) or Google Play, depending on where you bought Pro.

Shared configurations that you contributed to the cloud corpus may not be automatically removed by in-app account deletion because they may already have been used, endorsed, reported, or forked by other users. To request removal of shared configurations you submitted, email **scorecutstudio@gmail.com**. We may delete, tombstone, or anonymize shared-configuration records as needed for moderation, abuse prevention, legal compliance, and operational integrity.

## Changes to this policy

If this policy is updated, the "Last updated" date at the top will change. For material changes, the in-app and App Store listings will reference the updated policy.

## Your rights

If you have questions about this policy or want to request access, correction, export, or deletion of data associated with your account, email **scorecutstudio@gmail.com**. Local app data on your device can be removed by deleting the app or by deleting files you created in folders you chose.

## Jurisdiction

This policy is governed by the laws of New Zealand. The app is distributed through the Apple App Store and Google Play; for store-specific policies (purchase records, payment processing), see Apple's and Google's privacy policies.
