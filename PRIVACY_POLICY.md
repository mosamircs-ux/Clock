# Privacy Policy for Chronova Clock

**Effective Date:** November 19, 2026  
**Last Updated:** November 19, 2026

Chronova Clock (`com.chronova.clock`, "we", "our", or "us") is developed by **Mohamed Samir Amin** and is dedicated to protecting your privacy. This Privacy Policy describes how Chronova Clock collects, uses, and safeguards information when you use our mobile application on Android.

---

## 1. Overview & Core Philosophy
Chronova Clock is primarily an offline utility application providing world clock, alarm, stopwatch, timer, and widget functionality. We do not require personal user accounts, logins, or personal profile data to use the application, and we do not collect or store any personal user data on developer-operated servers. Your personal alarms, timers, and clock preferences remain stored locally on your device.

---

## 2. Information Collected and Shared by Third-Party Services (Google AdMob)
To support the ongoing maintenance and development of Chronova Clock, the application displays advertisements served by **Google AdMob** (Google Mobile Ads SDK, provided by Google LLC).

Google AdMob may automatically collect and share the following data types (all encrypted in transit via HTTPS) for advertising, analytics, and fraud prevention purposes:
- **Device or Other IDs:** Google Advertising ID (AAID), App Set ID, and device identifiers (`com.google.android.gms.permission.AD_ID`).
- **App Activity (App Interactions):** User product interactions, ad impressions, and ad click events.
- **App Info and Performance (Crash Logs & Diagnostics):** SDK performance telemetry, diagnostic metrics, and crash logs.
- **Location (Approximate Location):** IP address used to infer general coarse location for regional ad delivery.

For more information on how Google collects and uses your data, please review:
- [Google Privacy & Terms](https://policies.google.com/privacy)
- [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites)

---

## 3. Device Permissions Used
Chronova Clock requests only the permissions necessary to provide its core utility and advertising services:
- **`SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM`:** Required to trigger your alarms and timers precisely at scheduled times.
- **`POST_NOTIFICATIONS`:** Required on Android 13+ to display active alarm alerts, timer countdowns, and stopwatch notifications.
- **`VIBRATE`:** Enables tactile alarm and timer alerts.
- **`WAKE_LOCK` & `RECEIVE_BOOT_COMPLETED`:** Ensures alarms and scheduled timers trigger reliably after device sleep or restart.
- **`USE_FULL_SCREEN_INTENT` & `FOREGROUND_SERVICE` (`FOREGROUND_SERVICE_SPECIAL_USE`):** Displays full-screen alarm alerts and ongoing background notifications for running alarms, timers, and stopwatch sessions.
- **`INTERNET` & `ACCESS_NETWORK_STATE`:** Required by the Google Mobile Ads (AdMob) SDK to fetch and display banner and interstitial ads.
- **`com.google.android.gms.permission.AD_ID`:** Required by the Google Mobile Ads SDK on Android 13+ to deliver appropriate ads.

---

## 4. Data Security, Retention & Opt-Out Choices
- **Data Security:** Chronova Clock does not operate proprietary user databases. Any diagnostic or advertising signals processed by Google Mobile Ads SDK are encrypted in transit over HTTPS.
- **Local Data Deletion:** Alarms, timers, and world clock entries are stored strictly on your device and can be deleted inside the app or by clearing app storage / uninstalling the application.
- **Reset Advertising ID:** Open your device's **Settings** > **Google** > **Ads** > **Reset advertising ID**.
- **Delete Advertising ID / Opt Out of Ads Personalization:** Open **Settings** > **Google** > **Ads** > **Delete advertising ID** (or visit [Google Ads Settings](https://adssettings.google.com/)). When deleted, AdMob will only serve non-personalized contextual ads.

---

## 5. Children's Privacy
Chronova Clock is intended for general users aged 18+ and is not directed toward children under the age of 13. We do not knowingly collect personal information from children. If you believe that a child has provided personal information through third-party ad services, please contact us so we can assist promptly.

---

## 6. Open Source License Notice
Chronova Clock is distributed under the GNU General Public License v3.0 (GPLv3). The application respects user freedom and transparency.

---

## 7. Changes to This Privacy Policy
We may update our Privacy Policy periodically to reflect changes in our practices or legal requirements. Any modifications will be posted to this page with an updated Effective Date.

---

## 8. Contact Us
If you have any questions, feedback, or privacy requests regarding **Chronova Clock**, please contact the developer:
- **Developer:** Mohamed Samir Amin
- **Email:** [mosamircs12101996@gmail.com](mailto:mosamircs12101996@gmail.com)
- **Repository:** [https://github.com/mosamircs-ux/Clock](https://github.com/mosamircs-ux/Clock)
