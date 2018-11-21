
### Android OS 6+ may require Location Service to be switched on

Some users running Android OS 6+ (Marshmallow) have reported that the location service must be enabled for the application to see WiFi networks. 

Users using the the above versions of Android OS may need to turn on the location service, even though WiFi Analyzer does not explicitly require it. 

This appears to be attributed to permission model changes since Android Marshmallow, the knowledge of nearby WiFi access points is regarded as containing location information and is protected by location permission.

- Android documentation reference: [Hardware Identifier](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-hardware-id)

## Android Wi-Fi scanning overview documentation references
- [Wi-Fi scanning overview](https://developer.android.com/guide/topics/connectivity/wifi-scan)
- [Restrictions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-restrictions)
- [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)
- [Throttling](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-throttling)

### Android OS 9 Wi-Fi scanning permissions requirements 
- ACCESS_FINE_LOCATION or ACCESS_COARSE_LOCATION
- CHANGE_WIFI_STATE
- ACCESS_WIFI_STATE
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)

### Android OS 8 Wi-Fi scanning permissions requirements 
- ACCESS_FINE_LOCATION or ACCESS_COARSE_LOCATION or CHANGE_WIFI_STATE
- ACCESS_WIFI_STATE
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)
