# PessaBudget — Android project (v1.1)

A local-first Kenyan personal budget app prototype. It stores transaction records in app-private SharedPreferences and declares no INTERNET permission or cloud sync.

## Included
- Manual income and expense entry.
- M-Pesa SMS inbox scanning after the user grants `READ_SMS` permission.
- M-Pesa PDF statement text extraction through Android's document picker (text-based PDFs; scanned-image PDFs are not OCR'd).
- Review imported transactions before saving.
- Editable and deletable saved transactions (tap a transaction).
- Income, expense and net cash-flow overview.
- 50/30/20 targets with a basic category mapping for needs, wants, and savings/debt.
- CSV export of saved transactions using Android's document picker.
- Local-only transaction storage.

## Build
1. Open this folder in Android Studio (Hedgehog or newer; Android Gradle Plugin 8.7.3).
2. Use JDK 17 and allow Gradle to download Android/Compose/PDFBox build dependencies.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the generated APK on your Android phone.

## Important limitations
- This is Android Studio source code, not a compiled APK. The build environment used to prepare this project does not have Android SDK/Gradle installed, so it has not been compiled or tested on a physical phone.
- Google Play heavily restricts SMS permissions. This project is intended for personal sideloading/testing; a Play Store release would need to meet Google's SMS/Call Log permission policy or use user-selected message export instead.
- M-Pesa SMS/PDF formats can vary. Extraction is best-effort; review all imported records before saving. PDF import does not OCR scanned image-only statements.
- The 50/30/20 category mapping is deliberately simple and may need adjustment to match your own definition of needs and wants. The monthly income target is entered manually.
- CSV export is available. PIN/biometric app lock and encrypted backup are not included yet.
- App data is local to this installation. Uninstalling the app clears its records; export CSV regularly to keep a copy.

## Privacy
The app declares no INTERNET permission. SMS reading starts only after the user taps Scan M-Pesa SMS and grants Android permission. PDF files are selected through Android's system document picker. Imported transaction text is saved only in the app's private local preferences.
