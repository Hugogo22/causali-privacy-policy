# Privacy Policy for Causali

**Last Updated:** November 28, 2026  
**Effective Date:** November 28, 2026  

**Causali** is an offline-first food and symptom diary application for Android, developed by **Hugo EYNARD** (independent developer).

---

## Quick Summary

- **Offline-First Diary:** Causali has no user accounts and no cloud database for your diary. Your meals, symptoms, custom foods, recipes, goals, and correlations stay strictly on your device.
- **Optional Country Food Catalogs:** The app's only network use is downloading optional public food catalogs (such as a full country catalog) from the static catalog host, only when you open **Settings → Food catalogs** or install a catalog. Once downloaded, they work offline.
- **Zero Diary Data Collection:** Your food, symptom, and health entries never leave your device unless you yourself export a backup or share a recipe, custom food, or meal by QR code. The developer cannot view, access, or recover your data.
- **Full Privacy & Security:** Your diary is encrypted at rest, excluded from unencrypted cloud backups, and under your complete control.

---

## 1. Offline-First Architecture & Optional Catalog Downloads

- **Offline Diary:** All core features—logging meals, searching the bundled food catalog, scanning barcodes, tracking symptoms, creating recipes, computing correlations, and exporting/importing backups—run offline on your device without network access.
- **Optional Country Food Catalogs (Only Network Use):**
  - **No Background Requests by Default:** Causali makes zero network requests at startup or during normal diary use.
  - **User-Initiated Requests:** Opening **Settings → Food catalogs** fetches the public list of available catalogs (`index.json`). Tapping **Download** or **Update** downloads the compressed public catalog file (`.db.gz`) and verifies its SHA-256 checksum before installing it.
  - **Weekly Update Checks (Only While a Country Catalog Is Installed):** While at least one country catalog is installed, a background job (restricted by default to Wi-Fi / unmetered networks, configurable in **Settings → Food catalogs**) checks `index.json` weekly and updates installed catalogs when a newer version is published. Removing all country catalogs stops these checks immediately.
  - **Minimal Requests with Zero Identifiers:** Downloads use plain HTTPS `GET` requests with a static generic `User-Agent` (`Causali-Catalog/1`), no cookies, no query parameters, no device or user identifiers, and zero diary or symptom data.
  - **Catalog Hosting (`catalog.causali.fr` / Cloudflare R2):** Public catalog files are served from `catalog.causali.fr` via Cloudflare. As with any standard HTTPS connection on the Internet, Cloudflare transiently processes standard connection metadata (IP address, timestamp, and requested public file path) strictly to serve the static files and protect the service. No diary data or user accounts exist on the server.
- **No Third-Party Tracking & Strict Network Lockdown:**
  - Causali contains zero advertising SDKs, zero analytics trackers, and zero remote crash reporting services.
  - Google DataTransport's background telemetry components (bundled transitively by Google ML Kit) are removed in the application manifest so they cannot schedule or send background telemetry.
  - Android's Network Security Configuration (`network_security_config.xml`) blocks all cleartext HTTP traffic and trusts **no** Certificate Authorities by default (empty `<trust-anchors />`), allowing HTTPS **only** to `catalog.causali.fr`. No third-party library bundled in the app can connect to external servers.
  - **Google Play Services Note (ML Kit):** Barcode scanning and recipe text recognition use bundled on-device Google ML Kit models (images, barcodes, and recognized text never leave your device). On devices with Google Play Services, Google's ML Kit SDK makes a local Android IPC call (`TelemetryLogging`) to Google Play Services reporting basic API invocation status and timing (no images, barcodes, text, or diary data), independently of Causali's network permissions.

---

## 2. Information Handled on Your Device

All information you record is stored locally in the application's private sandbox on your device:

- **Meals & Nutrition:** Meal names, timestamps, portion weights in grams, nutritional values (calories, macros, micros), FODMAP classifications, and custom foods (including the food group you choose for them) or recipes you create.
- **Symptoms & Health:** Symptoms you choose to track (such as bloating, abdominal pain, cramps, nausea, diarrhea, constipation, headache, or fatigue), severity ratings (Mild, Moderate, Severe), and timestamps.
- **Goals & Preferences:** Daily calorie, macronutrient, and micronutrient targets, default meal schedules, food presets, the app language, display settings, and catalog download preferences (Wi-Fi-only toggle and cached list of available catalogs).
- **Correlations:** Statistical comparisons of single foods, food groups, FODMAP families, and nutrients (relative risk with exact 95% confidence intervals, Fisher's exact test, Phi coefficient, and p-values adjusted for multiple comparisons) computed on-device to help you discover associations between foods and symptoms.

---

## 3. Device Permissions

### Camera (Optional)
- **Purpose:** Used solely to scan retail grocery barcodes (EAN-13, EAN-8, UPC-A, UPC-E) against the offline food catalogs on your device, to scan Causali QR codes when you import a recipe, custom food, or meal shared by another user, and, when you choose to, to photograph a printed recipe so its ingredient list can be read.
- **Real-Time Memory Processing:** Camera frames, and a recipe photo you take, are analyzed temporarily in device memory (RAM) via Google ML Kit, on your device, and released immediately after analysis.
- **No Stored or Transmitted Photos:** Causali never saves, records, or transmits photos or video frames. A recipe photo is never written to storage or added to your gallery; only the text read from it is kept, in the recipe text field, until you save or discard the recipe.
- **Optional Access:** You can decline or revoke camera permission at any time and search or enter foods, barcodes, and recipes manually.

### Photos and Screenshots You Choose
- **Purpose:** When importing a recipe, you can pick a photo or screenshot with the Android photo picker, or share one to Causali from another app. Causali only receives the image you select; it does not request access to your photo library.
- **On-Device Text Recognition:** The image is read in device memory via Google ML Kit's on-device text recognition. The image is never copied, stored, or transmitted; only the recognized text is kept, in the recipe text field, until you save or discard the recipe.

### Network & Background Catalog Downloads
- **Declared Permissions:** `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, plus `WAKE_LOCK` and `RECEIVE_BOOT_COMPLETED` (added by AndroidX WorkManager).
- **Strict Purpose:** Used solely to fetch the public catalog list and download or update user-selected country catalogs via a foreground `dataSync` job, check the Wi-Fi-only preference, and resume the weekly update check after reboot while a country catalog is installed. They are never used to transmit personal data or contact any other servers.

---

## 4. Local Security & Storage

- **Encrypted Diary Database (`food_database.db`):** Your diary database (meals, food entries, symptoms, custom foods, recipes, and fallback snapshots of catalog foods referenced in your diary or recipes) is encrypted at rest using SQLCipher (AES-256).
- **Public Food Catalogs (Unencrypted, Read-Only):** The bundled catalog (`core.db`) and any downloaded country catalogs (`<id>.db`) contain only public open food data (zero personal data) and are stored separately as unencrypted, read-only SQLite files in Android's `noBackupFilesDir/catalogs/` directory (excluded from backups by the OS).
- **Settings & Catalog Preferences:** Default meal presets and nutrition goals stored in application settings are encrypted at rest using AES-256-GCM. Simple display preferences (meal period names, on/off options, and the app language) and catalog download settings (Wi-Fi-only toggle and cached catalog manifest) are stored unencrypted in the application's private storage.
- **Hardware-Backed Keys:** Encryption keys are generated and protected by the Android KeyStore using hardware-backed isolation (TEE or StrongBox) when available on your device.
- **Cloud Backup Exclusion:** Android Auto Backup and device-to-device migration rules are configured to exclude your diary database, settings, catalog preferences, and encryption keys from being uploaded to Google Drive or transferred unencrypted. `noBackupFilesDir/catalogs/` is also excluded from backups by Android.

---

## 5. Your Data Control & Deletion

- **Exporting Data:** You can export your full diary, custom foods, recipes, and settings (along with copies of the catalog foods they use, so the backup restores on any device) at any time as an unencrypted JSON file or a password-protected AES-256 encrypted ZIP archive using Android's system file picker. Once exported, you are responsible for safeguarding the file in your chosen location.
- **Importing Data:** You can restore or merge previous backups from files stored on your device.
- **Sharing by QR Code:** You can choose to display a QR code for one of your recipes, custom foods, or meals so that another Causali user can scan it. The code contains only that item (names, ingredients or foods, quantities, and nutrition and FODMAP values). It never contains your symptom history, goals, or anything identifying you. Nothing is sent over a network; the code only exists on your screen, and anyone who can see or photograph it can read its contents.
- **Removing a Country Catalog:** You can delete any downloaded country catalog at any time in **Settings → Food catalogs**. Its file is deleted immediately and weekly update checks stop if no country catalog remains installed, while foods already logged in your diary or recipes are preserved locally.
- **Deleting Records:** You can edit or delete individual entries directly within the diary at any time.
- **Erasing All Data:** You can permanently delete all local data, downloaded catalogs, and cryptographic keys by clearing the app's storage in Android Settings or by uninstalling Causali. Because no personal data exists on external servers, local deletion is complete and irreversible.

---

## 6. International Privacy Rights & Disclosures

### European Economic Area & UK (GDPR / UK GDPR)
- **Diary & Health Data (No Processing by the Developer):** Hugo EYNARD is the developer of Causali. Your food diary, symptoms, recipes, and goals remain exclusively on your device: the developer does not collect, receive, store, or otherwise process your diary or health data, and cannot act on requests concerning data that exists only on your device.
- **Optional Catalog Downloads:** If you choose to open **Settings → Food catalogs** or download a country catalog from `catalog.causali.fr`, requests only fetch static public files with zero identifiers or diary data; the hosting provider (Cloudflare) transiently processes the IP address and standard HTTPS connection metadata needed to deliver the files and protect the service.
- **Health Data:** Health and dietary entries are data concerning health. You decide what to enter; it is processed only on your device, under your sole control, for your personal use.
- **Access, Correction, Erasure, and Portability:** You can view, correct, delete, and export all of your data directly at any time using the in-app view, edit, delete, and export features.

### California (CCPA / CPRA)
- The developer does not collect, sell, rent, or share personal or sensitive personal information, and Causali does not engage in cross-context behavioral tracking.

---

## 7. Children's Privacy

Causali is not directed to individuals under 13 years of age (or under 16 in the EEA/UK) and does not collect personal information from anyone.

---

## 8. Medical & Health Disclaimer

**Causali is not a medical device and does not provide medical diagnoses, clinical advice, or treatment plans.**  
Nutritional data, FODMAP classifications, and statistical correlations are provided solely for personal tracking and informational purposes. Always consult a qualified physician, gastroenterologist, or registered dietitian before making medical decisions or beginning an elimination diet.

---

## 9. Changes to This Privacy Policy

Any revisions to this Privacy Policy will be published at https://hugogo22.github.io/causali-privacy-policy/en/ and summarized in the application's release notes.

---

## 10. Contact

For questions or feedback regarding this Privacy Policy, please contact:

- **Developer:** Hugo EYNARD  
- **Email:** hugo.eynard.dev@gmail.com  
