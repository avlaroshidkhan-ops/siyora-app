nam.github/workflows/main.yml

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true

      - name: Find newest project zip
        run: |
          ZIP=$(git log --pretty=format: --name-only --diff-filter=AM -- '*.zip' | grep -v '^$' | while read -r f; do [ -f "$f" ] && echo "$f" && break; done)
          if [ -z "$ZIP" ]; then echo "::error::No .zip file found. Upload the SIYORA zip to this repository."; exit 1; fi
          echo "Using: $ZIP"
          rm -rf build_app && mkdir build_app
          unzip -q "$ZIP" -d build_app
          PUB=$(find build_app -maxdepth 3 -name pubspec.yaml | head -n 1)
          if [ -z "$PUB" ]; then echo "::error::pubspec.yaml not found inside $ZIP"; exit 1; fi
          echo "APP_DIR=$(dirname "$PUB")" >> "$GITHUB_ENV"

      - name: Create Android project files
        run: |
          cd "$APP_DIR"
          flutter create --org com.siyora --project-name siyora --platforms android .
          rm -rf test
          M=android/app/src/main/AndroidManifest.xml
          grep -q 'android.permission.INTERNET' "$M" || sed -i 's#<application#<uses-permission android:name="android.permission.INTERNET"/>\n    <uses-permission android:name="android.permission.CAMERA"/>\n    <application#' "$M"
          sed -i 's/android:label="siyora"/android:label="SIYORA"/' "$M"
          for f in android/app/build.gradle.kts android/app/build.gradle; do
            [ -f "$f" ] || continue
            sed -i 's/minSdk = flutter.minSdkVersion/minSdk = 23/; s/minSdkVersion flutter.minSdkVersion/minSdkVersion 23/' "$f"
            grep -q 'checkReleaseBuilds' "$f" || sed -i '0,/^android {/s//android {\n    lint {\n        checkReleaseBuilds = false\n        abortOnError = false\n    }/' "$f"
            grep -n -A4 '^android {' "$f"
          done
          cat "$M"

      - name: Build APK
        run: |
          cd "$APP_DIR"
          flutter pub get
          flutter build apk --release

      - uses: actions/upload-artifact@v4
        with:
          name: SIYORA-APK
          path: ${{ env.APP_DIR }}/build/app/outputs/flutter-apk/app-release.apk
          retention-days: 14
