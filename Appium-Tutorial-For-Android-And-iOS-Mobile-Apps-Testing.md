# Setting Up the Desired Capabilities
1. Once Appium is installed, open the Appium. You will see the Server Start Window. It will be populated with the default host and port option which you can change. It also mentions the version of Appium being used.
2. Click on the "Start Server" button. A new server will be launched on the specified host and port, the server log output is also shown.
3. Click on the "New Session" under "Appium" or the magnifying glass icon at the upper right corner. In this screen, you can add your **desired capabilities** or the set of keys and values encoded in a JSON object that are being sent by Appium clients to the server when new session is requested.
     * Examples of capabilities:
          * Platform Name - example `"platformName": "iOS"`
          * Platform Version - example `"platformVersion": "11.0"`
          * Device Name - example `"deviceName": "iPhone 7"`
          * App - example `"/path/to/the/sample.app"`
4. Save the desired capabilities
5. You can use this now to start a new session. 

_For a detailed tutorial for the list of capabilities for both iOS and Android, visit this [page](http://appium.io/docs/en/writing-running-appium/caps/)._

# Setting Up XCode for iOS
