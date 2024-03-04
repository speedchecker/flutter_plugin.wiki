# Supported test types and result parameters.

## Set License key (for paid users)

for Android

`void setAndroidLicenseKey(String license)`

for iOS

`void setIosLicenseKey(String license)`

This method should be called before starting the test

## SpeedTest start

This function starts speed test:

`void startSpeedTest()`

This function starts speed test with custom server:

`void startSpeedTestWithServer(SpeedTestServer server)`

This function starts speed test with SpeedTestOptions:

`void startSpeedTestWithOptions(SpeedTestOptions options)`

This function starts speed test with SpeedTestOptions and custom server:

`void startSpeedTestWithOptionsAndServer(SpeedTestOptions options, SpeedTestServer server)`

## SpeedTest stop

This function stops speed test:

`void stopTest()`

## SpeedTestServer
Speed test custom server.

`String domain`

`String downloadFolderPath`

`String uploadFolderPath`

`String city`

`String country`

`String countryCode`

`int id`

## SpeedTestOptions
Speed test customization options.

Download speed test duration in milliseconds:

`int? downloadTimeMs`

Upload speed test duration in milliseconds:

`int? uploadTimeMs`

Download threads count:

`int? downloadThreadsCount`

 Upload threads count:

`int? uploadThreadsCount`

Max number of additional threads:

`int? additionalThreadsCount`

Connection timeout time in milliseconds:

`int? connectionTimeoutMs`

Enable/disable sending speed test results to SpeedChecker servers:

`bool? sendResultsToSpeedChecker`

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