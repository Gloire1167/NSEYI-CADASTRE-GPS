name: Construire NSEYI CADASTRE GPS

on:
  workflow_dispatch:
  push:
    paths:
      - 'NSEYI_CADASTRE_GPS_source.zip'
      - '.github/workflows/android.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Recuperer le projet
        uses: actions/checkout@v4

      - name: Decompresser le projet
        run: unzip -o NSEYI_CADASTRE_GPS_source.zip

      - name: Installer Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Installer Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Construire APK
        run: |
          cd NSEYI_CADASTRE_GPS
          gradle assembleDebug

      - name: Recuperer APK
        uses: actions/upload-artifact@v4
        with:
          name: NSEYI-CADASTRE-GPS-APK
          path: NSEYI_CADASTRE_GPS/app/build/outputs/apk/debug/app-debug.apk
