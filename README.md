.github/workflows/android-apk.yml

name: Build Color Sort Mania APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'Color_Sort_Mania_Android_Project.zip'
      - '.github/workflows/android-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Download project
        uses: actions/checkout@v4

      - name: Extract Android project
        run: unzip -q Color_Sort_Mania_Android_Project.zip -d .

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Install SDK packages
        run: |
          yes | sdkmanager --licenses
          sdkmanager 'platforms;android-35' 'build-tools;35.0.0'

      - name: Build APK
        working-directory: Color_Sort_Mania/android
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Color-Sort-Mania-debug-apk
          path: Color_Sort_Mania/android/app/build/outputs/apk/debug/app-debug.apk
