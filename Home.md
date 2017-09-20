# Build and Run app in command line.
* Make sure you have Gradle installed 
    - Type `which gradle`
    - Install [Gradle](https://gradle.org/install/) if needed
    - An easy way to install gradle - `brew update && brew install gradle`
    
* Build apk
   - Enter into app root directory
   - Create three files for three different environments, call them `data.yml`, `prod-data.yml`, `staging-data.yml` 
   - Add needed data into yml files with this format - `key: value`, e.g. (`app_name: Myia dev`)
   - Execute `./gradlew assembleDevDebug` if you want to build dev version, for prod - `./gradlew assembleProdDebug` and for staging `./gradlew assembleStagingDebug`.

* Run apk
    - Connect your device or start emuliator
    - Execute `./gradlew installDebug`on Mac/Linux and `gradlew installDebug` on Windows.

# Build and Run app in Android Studio.
* [Install](https://developer.android.com/studio/install.html?gclid=Cj0KCQjwgIPOBRDnARIsAHA1X3Qw3aTRJjCdpvYpDfe536ElLV7Aqc93LgwlLhlq2wSApwz-QkmzbEMaAqh1EALw_wcB) Android Studio
* Open android-app in AS
* Connect device or start emuliator
* Run the app from AS