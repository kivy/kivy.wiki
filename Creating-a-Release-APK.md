**Instructions for creating a signed, release APK, suitable for the Google Play Store**

_To make things easier, you should do all these commands in the same terminal, especially the steps 2 and 3 as step 3 depends on the exported variables, and `export` only affect the current shell (the program that runs in the terminal) session. Step 1 is only needed the first time you do a release, as you'll reuse your keys for subsequent releases, make sure not to erase your `~/keystores` directory, or you won't be able to release updates to your app._

0. You need to know about the Android APK signing process. If you do not, start by reading the official [Sign Your App](https://developer.android.com/studio/publish/app-signing.html) documentation.

1. You need to create the key:

        $ mkdir -p ~/keystores/
        $ keytool -genkey -v -keystore ~/keystores/<your-new-key>.keystore -alias <your-key-alias> -keyalg RSA -keysize 2048 -validity 10000

2. Than export some variables:

        $ export P4A_RELEASE_KEYSTORE=~/keystores/<your-new-key>.keystore
        $ export P4A_RELEASE_KEYSTORE_PASSWD=android
        $ export P4A_RELEASE_KEYALIAS_PASSWD=android
        $ export P4A_RELEASE_KEYALIAS=<your-key-alias>

3. Make release apk (will be signed automatically) using the :

        $ cd <your-project-folder>
        $ buildozer -v android release

4. Optimize it:

        $ ~/.buildozer/android/platform/android-sdk-20/build-tools/23.0.1/zipalign -v 4 ./bin/Your-App-0.1-release.apk ./bin/Your-App-0.1-release-optimized.apk