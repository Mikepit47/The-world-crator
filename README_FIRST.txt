THE WORLD CRATER — ANDROID APP PROJECT
=====================================

This is an Android Studio project that packages the current playable game
prototype into a fullscreen Android app. It is not a precompiled APK.

WHAT YOU NEED
-------------
- A Windows, Mac, or Linux computer
- Android Studio (free): https://developer.android.com/studio
- Internet access during the first project sync, so Android Studio can
  download the Android Gradle plugin and Android SDK components
- Your Android phone and a USB cable (optional; you can also copy the APK)

BUILD YOUR APK
--------------
1. Install and open Android Studio.
2. Choose "Open" and select the extracted folder named:
      the_world_crater_android_project
   Select the folder containing settings.gradle (not the app folder).
3. Wait for Gradle sync to finish. If prompted, install Android SDK
   Platform 35 and Android Build Tools using the prompts/SDK Manager.
4. From the menu choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. When the build finishes, click "locate" in the notification.
   The APK will usually be at:
      app/build/outputs/apk/debug/app-debug.apk
6. Copy app-debug.apk to your Android phone and tap it to install.
7. If Android asks, allow your file manager/browser to "Install unknown apps"
   for this one installation. Only install APKs you built or trust.

PLAY
----
The app opens The World Crater in fullscreen landscape mode. The game
files are bundled locally, so gameplay does not need an internet connection.

IMPORTANT
---------
- This packages the current 2D prototype, not a finished 3D voxel game.
- This project is unsigned for Play Store release. The debug APK is suitable
  for personal testing. A Play Store release needs a signed release build.
- Keep the project folder; you can use it for future updates.


BUILD THE APK USING ONLY YOUR PHONE (CLOUD BUILD)
-------------------------------------------------
The project also includes .github/workflows/build-apk.yml.
If you put the project files in a GitHub repository, GitHub Actions can
build the APK on its hosted computer.

PHONE-ONLY OVERVIEW
1. Create/sign in to a GitHub account in your phone browser.
2. Create a NEW PUBLIC repository named the-world-crater (public repos can
   use GitHub-hosted Actions on the free tier, subject to GitHub limits).
3. Extract this ZIP on your phone.
4. Upload the extracted project contents to the repository, preserving the
   .github/workflows/build-apk.yml path. Some phone file managers hide
   dot-folders; enable hidden files if necessary.
5. In the GitHub repository, open Actions, select "Build The World Crater APK",
   then tap "Run workflow".
6. Wait for the workflow to finish successfully.
7. Open the completed run, scroll to Artifacts, and download
   "The-World-Crater-APK". Extract the artifact ZIP to get app-debug.apk.
8. Tap app-debug.apk on your phone to install it. Android may ask you to
   allow your browser or file manager to install unknown apps.

Note: GitHub's interface changes occasionally. The cloud build requires
the workflow file to be committed in the repository. Do not upload only
the original project ZIP as a single file; upload its extracted contents.
