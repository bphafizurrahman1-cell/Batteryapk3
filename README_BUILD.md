# Battery Charging Info - Android App (Source)

This project is a complete Android Studio project. Open the folder in Android Studio and build the APK.

## Features
1. Time to full charge (estimated from current battery level)
2. Current battery temperature (°C)
3. Current charge % and remaining % to full
4. Battery health (Good/Dead/Overheat/etc.)
5. App logo included
6. Lock-screen overlay shows only "X min to full charge" centered (single line)
7. No notification bar info (uses overlay, no foreground notification)
8. All labels in English

## Build
- Open in Android Studio (Giraffe+)
- Sync Gradle
- Build > Build Bundle(s) / APK(s) > Build APK(s)
- APK will be in app/build/outputs/apk/debug/

## Permissions
- BATTERY_STATS (for remaining-charge time on supported devices)
- SYSTEM_ALERT_WINDOW (for lock-screen overlay) - grant via Settings > Apps > Battery Charging Info > Display over other apps

## Notes
- The charge-time estimate uses a simple 1%/min baseline. For accurate estimates, replace estimateMinutes() with a charge-rate calculation based on BatteryManager.EXTRA_CURRENT_NOW and EXTRA_VOLTAGE.
- Lock-screen overlay requires the user to grant "Display over other apps" permission.