# Supported test types and result parameters.

## Set Licence key (for paid users)

for Android

`void setAndroidLicenseKey(String license)`

for iOS

`void setIosLicenseKey(String license)`

This method should be called before starting the test

## SpeedTest start

This function starts speed test:

`void startSpeedTest()`

This function starts speed test with custom server:

`void startSpeedTestWithCustomServer(String domain, String downloadFolderPath, String uploadFolderPath, String city, String country, String countryCode, int id)`

## SpeedTest stop

This function stops speed test:

`void stopTest()`

## SpeedTest result

Plugin supports the following speed test result parameters:

This value returns speed test current status:

`String status`

This value returns speed test ping time in milliseconds:

`int ping`

This value returns speed test jitter time in milliseconds:

`int jitter`

This value returns real-time value of the current test progress (download or upload) in %:

`int percent`

This value returns real-time value of the current test speed (download or upload) in Mb/s:

`double currentSpeed`

This value returns final value of download speed in Mb/s:

`double downloadSpeed`

This value returns final value of upload speed in Mb/s:

`double uploadSpeed`

This value returns speed test server domain:

`String server`

This value returns speed test connection type (internet or WiFi):

`String connectionType`

This value returns speed test server information:

`String serverInfo`

This value returns user device information:

`String deviceInfo`

This value returns the amount of transferred download data in Megabytes:

`double downloadTransferredMb`

This value returns the amount of transferred upload data in Megabytes:

`double uploadTransferredMb`

This value returns user IP address.

`String ip`

This value returns user Internet Service Provider (ISP) name.

`String isp`

This value returns speed test error message:

`String error`

This value returns speed test warning message:

`String warning`