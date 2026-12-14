# Gambling Shield — Android starter project

এটি একটি Android Studio/Kotlin starter project; এখনো পরীক্ষিত/সাইনড APK নয়।

## কী আছে
- প্রথমবার VPN অনুমতি নিয়ে on-device DNS filtering VPN চালু করে।
- starter gambling-domain blocklist আছে।
- Self-Lock করলে ৬০ দিন পর্যন্ত অ্যাপের UI-তে Unlock/Reset/PIN পরিবর্তনের সুযোগ নেই।
- ৬০ দিন পূর্ণ হলে Unlock বাটন দেখা যাবে; নিজে থেকে আনলক হবে না।
- PIN ইনপুটটি কেবল ব্যবহারকারীর self-commit gesture: PIN কোনোভাবে সংরক্ষণ করা হয় না; Done চাপলে ইনপুট মুছে যায়।
- Boot receiver VPN consent থাকলে reboot-এর পরে service চালুর চেষ্টা করে।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- Android-এর সাধারণ অ্যাপ নিজেকে uninstall, force-stop, app-data clear, VPN permission revoke, Private DNS/অন্য VPN দ্বারা bypass হওয়া থেকে সম্পূর্ণ আটকাতে পারে না।
- সত্যিকারের device-level tamper resistance-এর জন্য Android Enterprise Device Owner / managed-device provisioning প্রয়োজন; এটি সাধারণ personal-phone install-এর সমতুল্য নয়।
- এই prototype DNS/IPv4 UDP port 53-এ সীমাবদ্ধ। DNS-over-HTTPS/TLS, IPv6 DNS, hardcoded IP, in-app resolver, alternate VPN/proxy bypass করতে পারে।
- Domain list ছোট starter list; সম্পূর্ণ বা নিয়মিত আপডেট হওয়া তালিকা নয়।
- DNS tunnel implementation prototype; release-এর আগে Android versions ও বিভিন্ন network-এ পরীক্ষা, IPv6 handling, packet validation, logging, privacy/security review আবশ্যক।
- ভুলভাবে VPN চালু থাকলে কিছু network lookup ব্যর্থ হতে পারে। অ্যাপটি কোনো ব্যক্তিগত PIN সংরক্ষণ করে না, কারণ সেটি পরে unlock-এ ব্যবহৃত হবে না।

## Build
1. Android Studio-তে এই folder খুলুন।
2. Gradle sync করুন (Android Gradle Plugin 8.7.3, Kotlin 2.0.21)।
3. Build > Build APK(s)।
4. নিজের ফোনে install করে VPN permission দিন এবং পরীক্ষা করুন।

## ব্যবহার
1. "Gambling Block চালু করুন" চাপুন এবং Android VPN permission অনুমোদন করুন।
2. PIN box-এ যেকোনো কিছু লিখুন (শুধু self-commit cue)।
3. Done চাপুন। এরপর টানা ৬০ দিন app UI-তে Unlock/Reset/PIN পরিবর্তনের সুযোগ থাকবে না।
4. ৬০ দিন পূর্ণ হলে Unlock বাটন দেখা যাবে; চাইলে Unlock করবেন, না চাইলে লক চালু রাখবেন।
4. মনে রাখবেন: এটি OS-level unremovable lock নয়।


## APK তৈরি (কম্পিউটার ছাড়াও GitHub Actions দিয়ে)
1. GitHub-এ নতুন repository তৈরি করুন।
2. এই ZIP-এর ভেতরের সব ফাইল repository-র root-এ upload/commit করুন।
3. `Actions` tab খুলুন। `Build Android APK` workflow চালু/নির্বাচন করুন।
4. workflow সফল হলে run-এর `Artifacts` অংশ থেকে `GamblingShield-debug-apk` নামের ZIP নামিয়ে `app-debug.apk` বের করুন।
5. Android ফোনে APK install করার আগে Android-এর "Install unknown apps" অনুমতি দিতে হতে পারে।

এই workflow APK build করার স্বয়ংক্রিয় নির্দেশনা; এটি নিজে থেকে APK তৈরি বা প্রকাশ করে না। GitHub-এ source upload ও workflow run করতে হবে।


## এই সংস্করণে করা অতিরিক্ত সংশোধন
- DNS প্যাকেটের UDP length যাচাই করা হয়, যাতে অতিরিক্ত/ভুল ডেটা DNS প্রশ্ন হিসেবে ধরা না পড়ে।
- DNS response-কে query হিসেবে ভুল করে প্রক্রিয়া করা হয় না।
- ব্লক না হওয়া ডোমেইনের DNS upstream ব্যর্থ হলে এখন SERVFAIL ফেরত দেয়; ভুলভাবে NXDOMAIN দেখায় না।
- ব্লক তালিকায় আরও কিছু পরিচিত betting/casino ডোমেইন যোগ করা হয়েছে।

## গুরুত্বপূর্ণ সীমাবদ্ধতা (অবশ্যই পড়ুন)
এটি এখনও পরীক্ষামূলক প্রোটোটাইপ, পূর্ণাঙ্গ বা নির্ভরযোগ্য জুয়া-সাইট ব্লকার নয়। এটি কেবল IPv4 UDP DNS port 53 পর্যবেক্ষণ করে। TCP DNS, IPv6, DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), VPN/proxy, সরাসরি IP ব্যবহার এবং বিকল্প DNS ব্যবস্থায় ব্লক এড়িয়ে যাওয়া সম্ভব। তালিকাটিও সম্পূর্ণ নয় এবং স্বয়ংক্রিয়ভাবে আপডেট হয় না। তাই বাস্তব জীবনে জুয়া থেকে দূরে থাকার একমাত্র বা নিশ্চিত সুরক্ষা হিসেবে এই APK-কে ব্যবহার করবেন না।

Self-Lock-এর PIN সংরক্ষণ করা হয় না এবং সেটি দিয়ে পরে আনলকও করা যায় না। অ্যাপের ডেটা মুছে ফেলা বা অ্যাপ আনইনস্টল করলে লোকাল lock flag হারিয়ে যেতে পারে। Android-এর সাধারণ অ্যাপ দিয়ে নিজের ফোনে শতভাগ tamper-proof lock তৈরি করা যায় না।


## ৬০ দিনের Self-Lock নোট
- Done চাপার সময় থেকে ৬০ × ২৪ ঘণ্টা গণনা শুরু হয়।
- সময় শেষ হলে কেবল Unlock করার সুযোগ আসে; স্বয়ংক্রিয়ভাবে Unlock হয় না।
- এই prototype সময় গণনার জন্য Android wall-clock ব্যবহার করে। ফোনের তারিখ/সময় পরিবর্তন করলে সময়সীমা প্রভাবিত হতে পারে। শক্তিশালী tamper resistance-এর জন্য server-backed trusted time এবং managed-device provisioning দরকার।


## ৬০ দিনের সময়-গণনা (Self-Lock)
- একইবার ফোন চালু থাকা অবস্থায় ৬০ দিনের সময় Android-এর monotonic elapsed clock দিয়ে গণনা হয়; সাধারণ Date/Time বা timezone পরিবর্তনে সময় কমে না।
- ফোন রিস্টার্ট হলে Android boot count দেখে পুনরায় যাচাই করে এবং wall-clock timestamp ব্যবহার করে। সময় পিছিয়ে দেওয়া শনাক্ত হলে Unlock আটকে থাকে।
- সীমাবদ্ধতা: reboot-এর পর কেউ ইচ্ছাকৃতভাবে তারিখ/সময় সামনে এগিয়ে দিলে সাধারণ Android অ্যাপ তা নির্ভরযোগ্যভাবে ঠেকাতে পারে না। Factory reset, app data clear/uninstall বা VPN permission বন্ধ করাও bypass করতে পারে। আরও শক্ত সুরক্ষার জন্য managed Device Owner provisioning এবং/অথবা trusted server time দরকার।
- এটি prototype; APK build ও বাস্তব ডিভাইসে পরীক্ষা না করা পর্যন্ত নির্ভরযোগ্য blocker ধরে নেবেন না।
