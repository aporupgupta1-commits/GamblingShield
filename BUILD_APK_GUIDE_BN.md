# Gambling Shield APK তৈরির নির্দেশিকা (বাংলা)

## এই মুহূর্তের অবস্থা
এই প্যাকেজটি Android Studio/Kotlin source project। এই পরিবেশে Android SDK/Gradle build runner নেই, তাই APK compile বা ফোনে install করে পরীক্ষা করা হয়নি। ZIP-টি APK নয়।

## GitHub Actions দিয়ে APK তৈরি
১. ZIP ফাইলটি ডাউনলোড করে ফোন/কম্পিউটারে Extract করুন।
২. GitHub-এ Sign in করে New repository তৈরি করুন (Public বা Private—আপনার পছন্দ)।
৩. Extract করা `GamblingShield` ফোল্ডারের ভেতরের সব ফাইল ও `.github` ফোল্ডার repository-র root-এ রাখতে হবে। ZIP ফাইলটিকে শুধু repository-তে upload করলে workflow চলবে না।
৪. Repository-তে `.github/workflows/android.yml` আছে কি না নিশ্চিত করুন।
৫. `Actions` tab-এ গিয়ে `Build Android APK` workflow খুলুন। `Run workflow` চাপুন। প্রথমবার GitHub Actions enable করতে হতে পারে।
৬. Run সফল হলে নিচের `Artifacts` অংশ থেকে `GamblingShield-debug-apk` download করুন। এটি ZIP; Extract করলে `app-debug.apk` পাবেন।
৭. APK ফোনে কপি করে install করুন। Android চাইলে Settings থেকে ওই file manager/browser-কে `Install unknown apps` অনুমতি দিন।

## যদি build ব্যর্থ হয়
Actions run-এর লাল error অংশের screenshot বা log এখানে পাঠান। সেই error অনুযায়ী source project সংশোধন করা যাবে।

## নিরাপত্তা সতর্কতা
এটি debug APK হবে, Play Store release বা security-audited build নয়। বর্তমান DNS filter IPv4 UDP port 53-এ সীমিত; encrypted DNS, অন্য VPN/proxy, direct IP বা অসম্পূর্ণ blocklist-এর কারণে জুয়া সাইট আটকানো নাও যেতে পারে। Self-Lock-ও uninstall বা app-data clear-এর বিরুদ্ধে স্থায়ী নয়।


## ৬০ দিনের Self-Lock আচরণ
Done চাপলে ৬০ দিনের কাউন্টডাউন শুরু হয়। এই সময় অ্যাপের UI-তে Unlock/Reset নেই। ৬০ দিন পূর্ণ হলে Unlock বাটন দেখা যায়, কিন্তু নিজে থেকে আনলক হয় না। ফোনের তারিখ বদলালে এই prototype-এর কাউন্টডাউন প্রভাবিত হতে পারে।


## APK ডাউনলোড
GitHub Actions সফল হলে repository-এর **Actions → Build Android APK → সর্বশেষ সফল run → Artifacts → GamblingShield-debug-apk** থেকে ZIP নামাতে হবে। ZIP খুললে `app-debug.apk` পাওয়া যাবে। এটি debug APK; Play Store release নয়। এই পরিবেশ থেকে আপনার GitHub account-এ push বা workflow চালানো সম্ভব নয়, তাই এখানে APK তৈরি হয়েছে বলে দাবি করা হচ্ছে না।
