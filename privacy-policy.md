# Privacy Policy for Auto Answer

**Effective Date:** November 17, 2025  
**Last Updated:** December 19, 2026 (version 1.30)

---

## Introduction

Auto Answer ("the App") is committed to protecting your privacy. This Privacy Policy explains how the App accesses, uses, and protects your information.

---

## Data Collection

Auto Answer accesses the following permissions and data on your device:

### 1. Contacts Permission
- **Purpose:** To identify incoming callers and determine which calls to auto-answer
- **Usage:** The App reads your contact list to match incoming phone numbers with saved contacts
- **Storage:** Contact data is processed locally on your device only

### 2. Phone State Permission
- **Purpose:** To detect incoming calls and manage call states
- **Usage:** The App monitors when calls are received to trigger auto-answer functionality
- **Storage:** Call state information is processed in real-time and not stored

### 3. Answer Phone Calls Permission
- **Purpose:** To automatically answer incoming calls from your contacts
- **Usage:** The App uses this permission to accept calls without manual interaction
- **Storage:** No call content, phone numbers or contact names are stored or recorded (the App only notes generic events such as "call answered", see "Diagnostic Report" below)

### 4. Modify Audio Settings Permission
- **Purpose:** To activate speakerphone when answering calls (optional feature)
- **Usage:** The App adjusts audio routing to enable hands-free calling
- **Storage:** Audio preferences are stored locally in app settings

### 5. Diagnostic Report (added in version 1.30)
- **Purpose:** To help you when you run into a problem with the App and ask us for help
- **When it is created:** Only when you ask for help. When you tap **Send** (or **What is included?**) on the "Get help" screen, the App runs its diagnostic check and creates the report at that moment. It is never created or sent in the background
- **What it is made of:**
    - **From Android, at the moment the report is created:** your phone model, Android version and language; which permissions and settings the App has (for example, whether the speaker helper is on, or whether the App may run while the phone sleeps); and Android's own record of the last few times the App was stopped (for example a crash, a freeze, or Android closing it to save battery or memory)
    - **From the App's settings:** whether auto answer and speaker mode are on, the answer delay, the blocking options, and how many contacts will be answered (a number only, no names)
    - **The App's own event history:** a short list of what the App itself did, such as "call answered", "call blocked", "permission missing" or "the app stopped with an error". It records only the App's own work. It does not track you: not what you do on your phone, not other apps, not your location
- **Storage:** The event history is kept on your phone, where only the App can read it, so a report can also explain a call that went wrong earlier. It is limited in size (old entries are removed automatically). The report itself is created only when you ask for help. Both are deleted when you uninstall the App or clear its data
- **Never included:** phone numbers, contact names, or any call content. Phone numbers are never written in full, and names are never written at all

---

### 6. Accessibility Service ("speaker helper")
- **Purpose:** To turn on the speakerphone during an automatically answered call, and to press the phone app's answer button on phones where Android does not let the App answer directly. Optional on most phones; required on Xiaomi, Redmi and POCO
- **Usage:** It works only with phone (dialer) apps. During a call it looks at the call screen to find the speaker and answer buttons and presses them. It is active only if you switch it on in your phone's Accessibility settings
- **Storage:** Nothing it sees on the screen is stored or shared; it keeps no screen content after the call

---

## How We Use Your Data

**All data processing happens locally on your device.** Auto Answer does NOT:

- ❌ Transmit any data to external servers (the App itself sends nothing; it only hands over to Google Play for the optional purchase, and to the YouTube app or your browser when you tap a setup video; see "Asking for Help" below for the one thing you can choose to send yourself)
- ❌ Upload contacts, call logs, or any personal information to the cloud
- ❌ Share your data with third parties
- ❌ Use analytics, tracking, or advertising services
- ❌ Collect usage statistics or crash reports
- ❌ Require an internet connection to answer or block calls (the internet is used only for the optional Premium purchase through Google Play and by YouTube for the optional setup videos)

**What the App DOES:**
- ✅ Process contact information locally to identify callers
- ✅ Store user preferences (settings) locally on your device
- ✅ Auto-answer calls based on your configured settings
- ✅ Answer and block calls without an internet connection

---

## Asking for Help (Get help, version 1.30)

The App has a "Get help" screen. It does **not** send anything by itself and has no server.

- When you tap **Send**, the App prepares an email to our support address and opens **your own email app**. Nothing leaves your phone unless **you** press send in your email app. You can read, change or delete the text before sending, or cancel.
- **What the email can contain:** the text you wrote, the problem category you chose, the App version, your Android version and phone model, which permissions and settings are on or off, the setup-check results, and (if you leave "Attach diagnostic report (no phone numbers or names)" ticked) the diagnostic report described above. The screen shows exactly what is included ("What is included?"), and you can untick the attachment.
- **What is never included:** phone numbers, contact names, contact lists, or any call content (no audio, no call history). Anything caller-related in the report appears only as masked or generic values.
- We use the email only to answer you and to fix the problem. We do not share it with third parties. You can ask us to delete it by writing to the address below.
- Email is handled by your email provider under its own privacy policy.

---

## Data Storage and Retention

### Local Storage Only
All data remains on your device and is stored using Android's standard app storage mechanisms:

- **Contacts:** Read from your device's contact database (not copied or stored separately)
- **Settings:** Stored in app's local SharedPreferences
- **Premium Status:** Stored locally with Google Play Billing purchase token
- **Diagnostic report:** Created only when you ask for help, stored locally in the App's private storage (see "Diagnostic Report")

### Data Deletion
All app data is automatically deleted when you:
- Uninstall the app
- Clear the app's data in Android Settings → Apps → Auto Answer → Storage → Clear Data

---

## Third-Party Services

### Google Play Billing
If you purchase the premium upgrade (one-time purchase; the price is shown in Google Play for your country), Google Play Billing processes the transaction. Google's privacy policy applies to payment processing:
- [Google Play Billing Privacy Policy](https://policies.google.com/privacy)

**What we receive from Google:**
- Purchase token (encrypted identifier confirming purchase)
- We do NOT receive payment card information or personal payment details

### YouTube (setup videos)
When you tap a setup video, it opens in the YouTube app or your web browser, outside Auto Answer. YouTube (Google) handles that visit under [Google's privacy policy](https://policies.google.com/privacy). The App passes on only the link to the video, and nothing opens unless you tap it.

---

## Your Rights and Control

You have complete control over your data:

### Permission Management
You can revoke any permission at any time:
1. Open Android Settings
2. Navigate to Apps → Auto Answer → Permissions
3. Toggle off any permission you wish to revoke

**Note:** Revoking the Contacts or Phone State permissions will prevent the app from functioning.

### Data Access
You can view what data the app stores:
1. Open Android Settings
2. Navigate to Apps → Auto Answer → Storage
3. View app data size and clear if desired

### Account Deletion
To completely remove all data:
1. Uninstall Auto Answer from your device
2. All local data will be permanently deleted

---

## Children's Privacy

Auto Answer is not directed at children under the age of 13. We do not knowingly collect personal information from children. The app is designed for:
- Elderly users who need assistance answering calls
- Caregivers managing phones for elderly family members
- Adults seeking hands-free call management

---

## Security

We implement security best practices:
- All data remains local on your device (secured by Android OS)
- The App does not transmit data, so there is no interception risk; a help email is sent only by your own email app and only when you press send
- App follows Android security guidelines
- Premium purchases use Google Play's secure billing system

---

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated "Last Updated" date. Continued use of the app after changes constitutes acceptance of the updated policy.

---

## App Permissions Summary

Required permissions and their justification:

| Permission | Usage | Data Shared? |
|------------|-------|--------------|
| READ_CONTACTS | Identify callers | No |
| READ_PHONE_STATE | Detect incoming calls | No |
| ANSWER_PHONE_CALLS | Auto-answer calls | No |
| MODIFY_AUDIO_SETTINGS | Activate speakerphone | No |
| CALL_SCREENING_ROLE | Screen incoming calls | No |
| Accessibility service (optional) | Press the speaker or answer button on the call screen | No |
| POST_NOTIFICATIONS, FOREGROUND_SERVICE | Short "Answering call" notice while a call is being answered | No |
| Battery optimization exemption | Keep working while the phone sleeps | No |
| INTERNET | Premium purchase through Google Play | No |

---

## Contact Us

If you have questions or concerns about this Privacy Policy or your data:

**Developer:** SlenderMind  
**Email:** slendermind.apps@gmail.com  
**App Support:** Through Google Play Store listing

**Response Time:** We aim to respond to privacy inquiries within 48 hours.

---

## Legal Compliance

This app complies with:
- Google Play Developer Program Policies
- Android Developer Policy
- General Data Protection Regulation (GDPR) principles (data minimization, local processing)
- California Consumer Privacy Act (CCPA) principles

---

## Data Protection Officer

For EU users or GDPR-related inquiries:  
**Contact:** slendermind.apps@gmail.com

---

**Summary:** Auto Answer is a privacy-focused app. All processing happens on your device. We do not collect, transmit, or share your personal data. Your contacts and call information never leave your device. The only thing that can leave your phone is a help email that you yourself send from your own email app, and it never contains phone numbers, contact names or call content.

---

*Privacy Policy Version 1.30*  
*Last Updated: December 19, 2026*  
*Version 1.0 effective November 17, 2025*
