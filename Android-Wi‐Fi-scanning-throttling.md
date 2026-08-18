## Android Wi-Fi Scanning Throttling

Android limits how often any app can scan for Wi-Fi networks. WiFiAnalyzer cannot scan faster than the OS allows, whatever the Scan Interval is set to.

### What throttling looks like

Android returns the previous scan results rather than an error. The display appears frozen, then jumps. This is not a bug.

On Android 11 and higher WiFiAnalyzer shows a notice while throttling is on. On Android 9 and 10 throttling still applies, but apps cannot query it, so no notice appears.

### Scan Interval

Options are 1 to 30 seconds, default 5. The sustained limit is one scan per 30 seconds, so shorter intervals cannot be maintained. They are still useful: the limit is a burst of four scans, so the first scans after opening the app arrive quickly.

### Turning throttling off

**Settings > Developer options > Networking > Wi-Fi scan throttling**, on Android 10 and higher. Requires developer options enabled. Wording and location vary by manufacturer, and some builds omit it. Applies to every app on the device.

### Limits by Android version

**Android 9 and higher, including Android 17 (API level 37)**
- Each foreground app: four scans per 2-minute period
- All background apps combined: one scan per 30-minute period

**Android 8.0 and 8.1**
- Each background app: one scan per 30-minute period
- Foreground scanning is not throttled

**Android 7 and earlier**
- No scan throttling

### References
- [Android Wi-Fi scanning overview — throttling](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-throttling)
- [Configure on-device developer options](https://developer.android.com/studio/debug/dev-options)
- [Android Pie introduced Wi-Fi scan throttling](https://www.androidauthority.com/wi-fi-scan-throttling-android-q-991910)
- [Android started heavily throttling Wi-Fi scanning in 9](https://www.androidpolice.com/2019/07/10/android-started-heavily-throttling-wi-fi-scanning-in-pie-google-confirms-its-here-to-stay)
