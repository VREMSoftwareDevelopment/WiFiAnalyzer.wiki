## Location Service Permission Requirements
Since the latest release of Android OS 9 (Pie), location services permission is required for Wi-Fi scanning to function. As a result, we had to update the application to request these permissions. As always, we will not store or transmit your location information at any time - privacy is important! However, for those users who wish to remain using the old version of the application, it will be available for any Android device using Android 8 (Oreo) and lower OS for a period of time.

### **Play Store Instructions:**
To install old version, just uninstall the latest version of the application from your device, go to the play store and install the application. It will automatically install old version, as long as device is not running Android 9 (Pie). Do not forget to disable automatic update.

### **F-Droid Instructions:**
To install old version, just uninstall the latest version of the application from your device. [F-Droid](https://f-droid.org/repository/browse/?fdid=com.vrem.wifianalyzer) website has different versions of APK available for download directly, select version 1.9.3 of the application, download and install it. Do not forget to disable automatic update.

### **GitHub Instructions:**
And last but not least, APK files are available in the release section of the application in the [GitHub](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer/releases).

## Android Wi-Fi scanning overview documentation references
- [Wi-Fi scanning overview](https://developer.android.com/guide/topics/connectivity/wifi-scan)
- [Restrictions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-restrictions)
- [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)
- [Throttling](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-throttling)

Request permission to access nearby Wi-Fi devices

### Android 13 (API level 33) or higher additional permissions requirements 
- NEARBY_WIFI_DEVICES
- Android documentation reference: [Permissions](https://developer.android.com/develop/connectivity/wifi/wifi-permissions)

### Android 10 (API level 29) and higher Wi-Fi scanning permissions requirements 
- ACCESS_FINE_LOCATION
- CHANGE_WIFI_STATE
- ACCESS_WIFI_STATE
- Location services must be enabled on the device
- Android documentation reference: [Permissions](https://developer.android.com/guide/topics/connectivity/wifi-scan#wifi-scan-permissions)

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

### Android OS 6 may require Location Service to be switched on
Some users running Android OS 6+ (Marshmallow) have reported that the location service must be enabled for the application to see Wi-Fi networks. Users using the the above versions of Android OS may need to turn on the location service, even though WiFiAnalyzer does not explicitly require it. This appears to be attributed to permission model changes since Android Marshmallow, the knowledge of nearby Wi-Fi access points is regarded as containing location information and is protected by location permission.
- Android documentation reference: [Hardware Identifier](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-hardware-id)

