### Android 8.0 and Android 8.1:

Each background app can scan one time in a 30-minute period.

### Android 9:

Each foreground app can scan four times in a 2-minute period. This allows for a burst of scans in a short time.

All background apps combined can scan one time in a 30-minute period.

### Android 10 and higher:

The same throttling limits from Android 9 apply. **There is a new developer option to toggle the throttling off for local testing (_under Developer Options > Networking > Wi-Fi scan throttling_)**.

### Android References:
* [Android Wi-Fi scanning overview documentation](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-throttling)
* [Configure on-device developer options](https://developer.android.com/studio/debug/dev-options)

### Other References:
* [Android Pie introduced Wi-Fi scan throttling](https://www.androidauthority.com/wi-fi-scan-throttling-android-q-991910)
* [Android started heavily throttling Wi-Fi scanning in 9](https://www.androidpolice.com/2019/07/10/android-started-heavily-throttling-wi-fi-scanning-in-pie-google-confirms-its-here-to-stay)

