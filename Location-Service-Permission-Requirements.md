## Location Service Permission Requirements

Android requires location permission before any app can see nearby Wi-Fi networks. WiFiAnalyzer never reads your location, and contains no code that asks the device where it is.

### Why Android requires it

Since Android 6 (Marshmallow), the list of nearby access points is treated as location data: the set of visible networks can identify where you are, with or without GPS. Android therefore puts scan results behind the location permission and requires location services to be switched on. This applies to every Wi-Fi analyzer app, not just this one.

### What WiFiAnalyzer does with your location

Nothing. The app:

- Never calls any Android API that returns a position. No GPS, network location, fused location provider, or geocoding.
- Only asks whether location services are switched on, so it can prompt you to enable them.
- Declares `NEARBY_WIFI_DEVICES` with `neverForLocation`, telling Android never to derive your location from its Wi-Fi data.
- Requests no internet permission, so it cannot transmit anything anywhere.
- Collects no data. No analytics, ads, tracking or accounts.

WiFiAnalyzer is GPLv3, so none of this has to be taken on trust. The only location code is [`LocationPermission.kt`](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/blob/main/app/src/main/kotlin/com/vrem/wifianalyzer/permission/LocationPermission.kt), and every call it makes is a boolean `isProviderEnabled` / `isLocationEnabled` check.

### Why NEARBY_WIFI_DEVICES does not replace it

`NEARBY_WIFI_DEVICES`, added in Android 13, removed the location requirement for apps connecting to nearby devices. It does not cover scanning. `WifiManager.startScan()` and `getScanResults()` still require `ACCESS_FINE_LOCATION` on every Android version to date, which Android's own documentation lists as required "even when your app targets Android 13 or higher". WiFiAnalyzer declares `NEARBY_WIFI_DEVICES` anyway because it is the correct permission to declare, but it cannot be used to drop the location permission.

### Requirements by Android version

**Android 13 (API level 33) and higher, including Android 17 (API level 37)**
- `ACCESS_FINE_LOCATION`
- `NEARBY_WIFI_DEVICES`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services enabled

**Android 10 (API level 29) through Android 12**
- `ACCESS_FINE_LOCATION`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services enabled

**Android 9**
- `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services enabled

**Android 8**
- `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION` or `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services enabled

**Android 6 and 7**
- Location services enabled. Since Marshmallow, knowledge of nearby access points is regarded as location information and protected by location permission.

### Older versions of the application

WiFiAnalyzer 1.9.3 and earlier ran on Android 8 and lower without location permission, because Android did not require it then. Those builds are in the [GitHub releases archive](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/releases) but are unmaintained, and cannot scan on Android 9 or newer: the requirement is enforced by the operating system, so an older version does not avoid it.

### References
- [Wi-Fi scanning overview](https://developer.android.com/guide/topics/connectivity/wifi-scan)
- [Restrictions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-restrictions)
- [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)
- [Wi-Fi permissions, Android 13 and higher](https://developer.android.com/develop/connectivity/wifi/wifi-permissions)
- [Hardware Identifier](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-hardware-id)
