# Android app

GitHub Actions builds this on every change to `index.html` or this folder:

- **phone-test-apk**: install straight on an Android phone to try it
- **play-store-aab**: signed bundle to upload to Google Play (needs the `LOTTO_KEYSTORE_B64` and `LOTTO_STORE_PASSWORD` secrets)

The version number goes up by one on each build.
