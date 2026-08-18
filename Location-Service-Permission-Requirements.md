## Location Service Permission Requirements

**Short answer:** Android — not WiFiAnalyzer — requires location permission before *any* app is allowed to see the Wi-Fi networks around you. WiFiAnalyzer never reads your location. It contains no code that asks the device where it is.

### Why Android requires it

Since Android 6 (Marshmallow), the list of Wi-Fi access points near you is treated as location data in its own right: the set of visible networks can identify where you are, with or without GPS. Android therefore puts Wi-Fi scan results behind the location permission and requires location services to be switched on. This applies to every Wi-Fi analyzer app, on every version of Android since — it is not something WiFiAnalyzer chose.

### What WiFiAnalyzer does with your location

Nothing at all. Specifically, the app:

- **Never calls any Android API that returns a position.** No GPS, no network location, no fused location provider, no geocoding, no coordinates of any kind.
- **Asks the system exactly one kind of question about location:** "are location services switched on?" — a yes/no check, used only to prompt you to enable them, because Android will not return scan results otherwise.
- **Declares `NEARBY_WIFI_DEVICES` with the `neverForLocation` flag**, which tells Android explicitly that it must never use the app's Wi-Fi data to derive your location.
- **Requests no internet permission**, so it cannot transmit anything anywhere, to us or to anyone else.
- **Collects no data.** No analytics, no ads, no tracking, no accounts.

WiFiAnalyzer is open source under the GPLv3 — none of the above has to be taken on trust. The only location code in the app is [`LocationPermission.kt`](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/blob/main/app/src/main/kotlin/com/vrem/wifianalyzer/permission/LocationPermission.kt), and every call it makes is a boolean `isProviderEnabled` / `isLocationEnabled` check.

### "Android 13 added NEARBY_WIFI_DEVICES — why do you still ask for location?"

This is the most common question about this page, and it is a reasonable one. `NEARBY_WIFI_DEVICES` was introduced in Android 13 (API level 33) so that apps connecting to nearby devices would no longer need location permission.

It does not cover Wi-Fi *scanning*. The two methods WiFiAnalyzer depends on — `WifiManager.startScan()` and `WifiManager.getScanResults()` — still require `ACCESS_FINE_LOCATION` on every Android version to date. Android's own [Wi-Fi permissions documentation](https://developer.android.com/develop/connectivity/wifi/wifi-permissions) lists both methods as requiring `ACCESS_FINE_LOCATION` "even when your app targets Android 13 or higher."

WiFiAnalyzer declares `NEARBY_WIFI_DEVICES` anyway, with `neverForLocation`, because it is the correct permission to declare — but it cannot be used to drop the location permission. If Android ever changes this, WiFiAnalyzer will stop asking.

### Requirements by Android version

#### Android 13 (API level 33) and higher
- `ACCESS_FINE_LOCATION`
- `NEARBY_WIFI_DEVICES`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/develop/connectivity/wifi/wifi-permissions)

No Android release since 13 has changed these requirements, including Android 17 (API level 37).

#### Android 10 (API level 29) through Android 12
- `ACCESS_FINE_LOCATION`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)

#### Android 9
- `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION`
- `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)

#### Android 8
- `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION` or `CHANGE_WIFI_STATE`
- `ACCESS_WIFI_STATE`
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)

#### Android 6 and 7
Some users running Android 6 (Marshmallow) and later have reported that location services must be enabled before the application can see any Wi-Fi networks. This comes from the permission model changes introduced in Marshmallow, where knowledge of nearby Wi-Fi access points is regarded as containing location information and is protected by location permission.
- Android documentation reference: [Hardware Identifier](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-hardware-id)

### Older versions of the application

WiFiAnalyzer 1.9.3 and earlier ran on Android 8 and lower without location permission, because Android did not require it at the time. Those builds are still in the [GitHub releases archive](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/releases), but they are unmaintained, and they cannot scan on Android 9 or newer — the permission requirement is enforced by the operating system, so an older app version does not avoid it.

### Android Wi-Fi scanning documentation

- [Wi-Fi scanning overview](https://developer.android.com/guide/topics/connectivity/wifi-scan)
- [Restrictions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-restrictions)
- [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)
- [Throttling](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-throttling) — see also [Android Wi-Fi scanning throttling](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/wiki/Android-WiFi-scanning-throttling)
