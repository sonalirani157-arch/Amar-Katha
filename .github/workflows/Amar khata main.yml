name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - name: Prepare project files
        run: |
          test -f index.html || { echo "index.html not found in repository root"; exit 1; }
          rm -rf android www node_modules package-lock.json
          mkdir www
          cp index.html www/
          echo '{"name":"amar-khata","version":"1.0.0","private":true}' > package.json
          echo '{"appId":"com.amarkhata.app","appName":"Amar Khata","webDir":"www"}' > capacitor.config.json
      - name: Install Capacitor
        run: |
          npm install @capacitor/core@7 @capacitor/android@7
          npm install -D @capacitor/cli@7
      - name: Create Android project
        run: npx cap add android
      - name: Build APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: amar-khata-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
