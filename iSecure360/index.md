# Privacy Policy: iSecure360

**Effective date:** 7 December 2026
**Last updated:** 7 December 2026

This policy explains what personal data the **iSecure360** mobile app
(Android: `com.asat.sg.isecure360`, iOS: `com.asat.sg.isecure360.app`)
collects, why, who it is shared with, and the choices you have.

iSecure360 is made by **A-SAT Pte Ltd** ("A-SAT", "we", "us"), Singapore.

## 1. Who is responsible for your data

iSecure360 is a workforce app for security officers. You can only use it
with an account created by your employer or the security agency you work
for (your "**agency**").

- Your **agency** decides what is collected about you and why, and is the
  organisation responsible for your personal data under Singapore's
  Personal Data Protection Act 2012 (PDPA).
- **A-SAT** provides and runs the iSecure360 platform for your agency and
  processes your data on the agency's behalf and instructions (as a "data
  intermediary" under the PDPA).

For requests about your data (access, correction, deletion), please contact
your agency first. You can also contact us (section 11) and we will pass
your request on and help your agency answer it.

## 2. Data the app collects

What is collected depends on the features your agency has switched on.

| Data                                                                                                                                                                                 | When                                                                                       | Why                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| **Account details**: name, username, email, phone, staff ID, role, employment details                                                                                                | When your agency creates your account; shown in the app                                    | Sign-in, showing your own records, permissions                             |
| **Attendance**: clock-in and clock-out times, site, **selfie photo**, QR code scanned, and your **location** at the moment you clock in or out                                       | When you clock in or out                                                                   | Recording attendance; letting your supervisor confirm you were at the site |
| **Guard tour patrols**: checkpoints scanned (NFC or QR), times, photos and comments, and your **location** at each scan                                                              | During a patrol                                                                            | Proving the patrol was done at each checkpoint                             |
| **Live patrol trail**: your **location**, about every 20 seconds, **also while the app is in the background**                                                                        | Only while a patrol you started is in progress, and only if your agency has turned this on | Letting the control room follow the patrol route                           |
| **SOS**: your **location**, updated about every 15 seconds, **also while the app is in the background or the screen is locked**                                                      | Only after you raise an SOS, until the alarm is closed or cancelled                        | Getting help to you                                                        |
| **Reports and requests**: incidents, occurrences, fault reports, checklists, training, leave, uniform requests, with any photos, signatures and text you add                         | When you submit them                                                                       | The work processes of your agency                                          |
| **Information about other people that you enter**: visitors (name, contact, vehicle plate, ID details your agency asks for), key holders, job applicants, people in incident reports | When you record them                                                                       | The security and HR processes of your agency                               |
| **Payroll**: payslips and payroll details                                                                                                                                            | When you view them                                                                         | Showing you your own pay                                                   |
| **Face sign-in** (optional): a photo of your face                                                                                                                                    | When you set up face sign-in and each time you sign in with it                             | Confirming it is you (see section 3)                                       |
| **Device and app information**: device model, operating system, app version, an installation ID and a push notification token                                                        | When you use the app                                                                       | Sign-in security, sending notifications, supporting the app version        |
| **Diagnostic logs**: errors and failed requests (never passwords, photos or signatures)                                                                                              | When something goes wrong, or when you tap "Send diagnostics"                              | Fixing problems                                                            |

We do **not** collect contacts, call logs, messages, browsing history or
advertising identifiers, and the app contains no advertising.

## 3. Location, camera and biometrics

**Location.** The app uses your device's precise location only:

- at the moment you clock in or out, and at each checkpoint scan;
- in the background **only** during an SOS you raised, or during a guard
  tour patrol you started when your agency uses the live patrol trail.
  While this happens, Android shows a permanent "Sharing your location"
  notification and iOS shows the blue location indicator. Sharing stops
  automatically when the SOS is closed or the patrol ends.

The app never tracks your location outside these moments. You can refuse
location permission; SOS alarms and clock-ins then go through without a
position.

**Camera and photos.** Used only for the selfie at clock-in, QR codes, and
photos you choose to add to reports and checkpoints.

**NFC.** Used only to read guard tour checkpoint tags.

**Face sign-in** (only if your agency enables it and you choose to set it
up):

- Before taking the photo, the app checks on your phone that a live person
  is in front of the camera (blink and head turn). This check uses Google
  ML Kit on the device; nothing from it is sent anywhere.
- The photo you enrol is sent to your agency's iSecure360 server, stored
  there encrypted, and must be approved by an administrator before it works.
- When you sign in with your face, the new photo is compared with the
  enrolled one by a face-matching service your agency's platform uses
  (Amazon Web Services Rekognition, or a self-hosted CompreFace server). The
  service compares the two photos and returns a match score; it does not
  keep them.
- Photos are not stored on your phone. You can remove face sign-in at any
  time in Settings, which deletes your enrolled photo.

**Fingerprint / Face ID sign-in** (optional): your fingerprint or face is
checked by your phone's own system. **No biometric data leaves your phone**
and we never receive it. The app only stores a security key in your
phone's secure hardware, and the server keeps the matching public key.

## 4. How we use the data

Only to provide the iSecure360 service to your agency and to you: signing
you in, recording attendance and patrols, getting help to you in an SOS,
running your agency's reports and requests, sending notifications, keeping
the app secure and fixing problems. We do not sell personal data, use it
for advertising, or track you across other apps and websites.

## 5. Who the data is shared with

- **Your agency** (supervisors, control room and administrators with the
  right permissions) sees the data recorded in the app.
- **Service providers** that help run the service, only for that purpose:
  - Google Firebase Cloud Messaging: delivering push notifications (device
    token and the notification content);
  - Apple Push Notification service: delivering notifications on iPhone;
  - the face-matching service named in section 3, if face sign-in is used;
  - our hosting provider for the iSecure360 servers: **[TO FILL: provider
    and country]**.
- **Authorities**, if the law requires it.

The SOS alert gives the control room a link to open your position in
Google Maps on their side; the app itself does not send your location to
Google.

## 6. Where the data is stored

On the iSecure360 servers that run your agency's workspace
(`<agency>.isecure360.asia`), hosted in **[TO FILL: country]**. If data is
transferred outside Singapore, we make sure it is protected to a standard
comparable to the PDPA.

## 7. How long the data is kept

Your agency decides how long your records are kept, in line with its own
legal and business needs. Some data has a fixed limit:

- diagnostic logs are deleted after 30 days;
- [TO FILL: other limits, e.g. patrol trail points, face sign-in attempts].

When your account is removed, your agency deletes or anonymises your data
unless it must keep it by law.

## 8. Security

Data is sent over encrypted connections (HTTPS). Access in the portal is
limited by roles and permissions, sign-in can require two-factor codes,
and your agency can sign out inactive sessions automatically. No system is
completely secure, but we work to protect your data and will notify your
agency of a data breach as the PDPA requires.

## 9. Your choices and rights

- **Permissions:** you can turn off location, camera, notifications and
  NFC in your phone's settings; the related features then stop working.
- **Optional features:** face sign-in and fingerprint / Face ID sign-in can
  be turned off at any time in the app's Settings.
- **Access, correction, withdrawal of consent and deletion:** ask your
  agency, or contact us (section 11). Under the PDPA you can ask for your
  personal data and how it was used, and for it to be corrected.

## 10. Children

The app is for working adults. It is not meant for anyone under 18 and we
do not knowingly collect data from children.

## 11. Contact us

A-SAT Pte Ltd
200 Jalan Sultan, Textile Center, Singapore 199018
Data Protection Officer: Software Developer
Email: <developer.asat@gmail.com>

## 12. Changes to this policy

We may update this policy when the app or the law changes. The new version
is posted at this address with a new "Last updated" date. For important
changes, we will also tell you in the app or through your agency.
