NYVORA Android starter

This package contains the HTML preview wrapped for Capacitor.
It is a UI demo only: messages are local to the device and are not yet synced between users.

Build on a computer with Android Studio:
1. Install Node.js 20+ and Android Studio.
2. In this folder run:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. In Android Studio choose Build > Build Bundle(s) / APK(s) > Build APK(s).

For a real multi-user messenger, add authentication, database and realtime messaging backend.
