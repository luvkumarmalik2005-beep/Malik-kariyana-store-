# Malik Kirana Store — Android app project

This Android Studio project wraps the supplied `index.html` Kirana Shop Manager in an Android WebView. The app keeps the original POS, inventory, udhaar, expenses, reports and settings UI. Local data uses the page's `localStorage`, backed by WebView DOM storage on the phone.

## Build the APK
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this `KiranaShopManager` folder in Android Studio.
3. Let Gradle sync finish. Use JDK 17 if prompted.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).

For a signed release APK, use **Build → Generate Signed Bundle / APK** and create a signing key.

## Notes
- Internet permission is enabled because the supplied page loads Tailwind CSS and Google Fonts from their CDNs.
- Analytics and the hosting-provider ad script were removed from the local app copy.
- Shop records are stored locally on this device/browser profile. They are not automatically synchronized between phones. Use the in-app Full Backup option regularly.
- Initial staff PINs in the supplied HTML are demo defaults; change them in Settings before real use.
