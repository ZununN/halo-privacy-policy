# Halo Privacy Policy

**Effective date:** December 4, 2026
**Developer:** Singleton Studio
**Contact:** [singletonstudiohelp@gmail.com](mailto:singletonstudiohelp@gmail.com)

This Privacy Policy explains what information the Halo app for iPhone ("Halo", "the app") collects, why, and what choices you have. Halo is a camera and photo editor: you can take photos with live filters and apply filters and editing tools to photos from your library.

## 1. Summary

- Your photos are processed **on your iPhone**. Halo does not upload your photos or videos to our servers or to any third party.
- Voice editing uses the microphone and speech recognition **on your iPhone**. Your voice and what you say are not sent to us or to any third party.
- Halo does not require an account and does not ask for your name, email address or phone number.
- Halo uses **Google Firebase Crashlytics** (crash reports) and **Google Firebase Analytics** (app usage statistics). These receive technical and usage data linked to a random identifier created by the app, not to your name.
- Halo does not use the advertising identifier (IDFA), does not show ads and does not sell your data.

## 2. Information we collect and why

### 2.1 Photos, camera and photo library

- **Camera.** Halo uses the camera so you can take photos and see filters live while shooting.
- **Photo library.** Halo reads your photo library so it can show your photos in its Gallery and let you edit them, and it saves photos you take or edit back to your library.
- All filters, edits and AI tools run **on your device**. Your photos stay on your iPhone.
- **Scene suggestions.** In the editor, Halo uses Apple's Vision framework on your device to recognize the type of scene in a photo (for example, a portrait) and suggest filters that suit it. The result is not stored or sent anywhere.
- Access is granted through the standard iOS permission prompts. You can change it at any time in **Settings > Privacy & Security > Camera / Photos**.

### 2.2 Location data in photo metadata

Halo does not access your device location and does not ask for location permission. Photos may already contain location information (GPS metadata) written by the camera. When you save or export a photo, Halo lets you keep the existing location, remove it, remove all photo information, or set a location you pick on a map. This happens only on your device, and the coordinates are never sent to us or to analytics. The map picker shows Apple Maps, provided by Apple.

### 2.3 Crash reports (Firebase Crashlytics)

When the app crashes, Firebase Crashlytics sends a crash report to Google. A report includes technical information such as the stack trace, device model, iOS version, app version and the state of the app at the time of the crash. Halo attaches to each report a **random app installation ID** and a **random session ID** (see 2.5). We use crash reports only to find and fix bugs.

### 2.4 Usage analytics (Firebase Analytics)

Halo uses Firebase Analytics to understand how the app is used so we can improve it. This includes:

- **Events the app logs:** actions you take on app screens (for example, opening a screen, choosing a filter, moving a slider, taking or saving a photo, starting an AI tool) and how long you wait for longer operations (for example, AI processing, model downloads, saving or exporting) together with whether they succeeded, were cancelled or failed. Events contain only technical values such as filter or tool identifiers, setting values and counts. They do **not** contain your photos, the names you give to filters, text you type, your voice or what you say (for voice editing, only the length of the recognized phrase is logged), or location coordinates.
- **Data Firebase Analytics collects automatically**, such as app version, iOS version, device model, language, approximate country or region, first open, session start and app updates, and a Firebase app instance ID.
- Halo uses Firebase Analytics **without** the advertising identifier (IDFA) and without Google Ads conversion measurement.

### 2.5 App identifiers

- **Installation ID:** a random identifier (UUID) created on the first launch and stored on your device. It is not linked to your name, email or Apple ID. It is sent with analytics events and crash reports and is set as the user ID in Firebase Analytics and Crashlytics. Deleting the app deletes it; a new one is created after reinstalling.
- **Session ID:** a random identifier created each time the app starts. It is used to group the events of one app session.

### 2.6 AI model downloads (Hugging Face)

Some AI tools (for example, object removal, depth effects, upscaling, deblurring, colorizing and face restoration) need a machine-learning model that is downloaded on demand from **Hugging Face** (huggingface.co). The download is a standard file request: like any web server, Hugging Face may receive technical information such as your IP address. No photos or personal data are sent; the models then run fully on your device. By default, models are downloaded only over Wi-Fi; you can change this in the app's Settings.

### 2.7 Data stored on your device

Halo stores its settings (such as the theme and the Wi-Fi-only download option), your filter list and favorites, downloaded AI models, caches and the installation ID in the app's storage on your iPhone, in a container shared with Halo's Photos editing extension. This data does not leave your device, except for the identifiers described above. The Photos editing extension does not send analytics or crash reports.

### 2.8 Microphone and speech recognition (voice editing)

- Halo's voice editing lets you describe an edit out loud (for example, "make it warmer"). Halo uses the **microphone** only while you are recording after tapping the microphone button, and it asks for microphone and speech recognition permission through the standard iOS prompts.
- Your speech is turned into text **on your iPhone** using Apple's on-device speech recognition (SpeechAnalyzer). The phrase is then interpreted **on your iPhone** by Apple's built-in on-device language model (Apple Foundation Models) to choose a filter and slider changes.
- Halo does not record or save audio, and does not send your voice or the recognized text to us, to analytics, to crash reports or to any third party. Analytics receive only technical values such as the length of the phrase, the number of changes and the chosen filter identifier (see 2.4).
- If the speech recognition language files are not yet on your iPhone, iOS may download them from Apple. No audio or text is sent as part of this download.
- You can change microphone and speech recognition access at any time in **Settings > Privacy & Security > Microphone / Speech Recognition**.

## 3. Third-party services

| Service | Provider | Purpose | Privacy policy |
|---|---|---|---|
| Firebase Crashlytics | Google LLC | Crash reports | [Firebase privacy](https://firebase.google.com/support/privacy), [Google Privacy Policy](https://policies.google.com/privacy) |
| Firebase Analytics | Google LLC | Usage analytics | [Firebase privacy](https://firebase.google.com/support/privacy), [Google Privacy Policy](https://policies.google.com/privacy) |
| Hugging Face | Hugging Face, Inc. | Hosting of AI model files | [Hugging Face Privacy Policy](https://huggingface.co/privacy) |
| Apple Maps | Apple Inc. | Map in the location picker | [Apple Privacy Policy](https://www.apple.com/legal/privacy/) |

We do not sell, rent or share your information with anyone for advertising or marketing.

## 4. Data retention

- Data on your device is kept until you delete it or delete the app.
- Crash reports and analytics data are kept by Google according to Firebase's retention settings and policies (see the [Firebase privacy page](https://firebase.google.com/support/privacy)), and are then deleted automatically.

## 5. Your rights and choices

- You can allow or deny access to the camera, photo library, microphone and speech recognition at any time in iOS Settings. Halo keeps working with the features that do not need that access.
- You can remove location or all metadata from photos when saving or exporting them.
- Deleting the app removes all data Halo stored on your device, including the installation ID.
- Depending on where you live (for example, under the GDPR in the EU/UK or the CCPA in California), you may have the right to access, correct or delete personal data and to object to or restrict its processing. To make a request, email us at [singletonstudiohelp@gmail.com](mailto:singletonstudiohelp@gmail.com). Because we do not know who you are, it helps to include the installation ID if you can provide it, so we can find the data related to it.

## 6. Children

Halo is not directed at children under 13 (or the minimum age required in your country), and we do not knowingly collect personal information from children. If you believe a child has provided us with personal information, contact us and we will delete it.

## 7. Security

Data sent to Firebase and model downloads use encrypted connections (HTTPS). Photos, your voice and recognized speech are processed on your device and are not transmitted.

## 8. Changes to this policy

We may update this Privacy Policy from time to time. The updated version will be published on this page with a new effective date. If the changes are significant, we will let you know in the app or in the App Store release notes.

## 9. Contact

Singleton Studio
Email: [singletonstudiohelp@gmail.com](mailto:singletonstudiohelp@gmail.com)
