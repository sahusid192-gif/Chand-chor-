# Chand Chor — Android project

Aapki original `Chand Chor.html` game ko `www/index.html` mein rakha gaya hai. Game ka gameplay code badla nahi gaya; PWA manifest, offline cache aur app icon add kiye gaye hain.

## Phone se build karne ka aasaan tareeqa

1. Is ZIP ko extract karein.
2. GitHub par naya repository banayein: `chand-chor`.
3. Is folder ki saari files repository ke `main` branch mein upload karein.
4. Repository ke **Actions** tab mein `Build Chand Chor Android` workflow kholein.
5. **Run workflow** dabayein (ya `main` par push ke baad automatic build chalega).
6. Build complete hone par workflow run ke neeche **Artifacts** mein `chand-chor-android-build` download karein.
7. ZIP artifact ke andar debug APK milega. Use apne Android phone par install karke test karein.

## Play Store ke liye zaroori baat

Workflow ek release `.aab` bhi banata hai, lekin woh **unsigned** hoga. Google Play par upload karne se pehle app ko apni permanent upload key se sign karna zaroori hai. Apni signing key ko sambhal kar rakhein; future updates ke liye wahi key chahiye. Keystore/password kisi ko share na karein.

## App identity

- App name: Chand Chor
- Package ID: `com.chandchor.game`
- Web directory: `www`

Package ID ko Play Store par pehli baar publish karne se pehle final kar lein; baad mein badalna app ko alag app bana dega.

## Important

Yeh source project hai, ready-made signed APK/AAB nahi. Android build GitHub Actions ke cloud runner par hota hai, isliye phone par Android Studio install karne ki zaroorat nahi.
