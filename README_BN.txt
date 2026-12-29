অফিসের কাজ — Android APK তৈরি

এই ZIP-এ আপনার সর্বশেষ HTML ফাইলটি Android WebView অ্যাপের মধ্যে রাখা হয়েছে। এটি সরাসরি APK নয়; GitHub Actions অথবা Android Studio দিয়ে APK build করতে হবে।

সহজ পদ্ধতি: GitHub Actions দিয়ে APK তৈরি
1. ZIP extract করুন।
2. OfficeTasksAndroid ফোল্ডারের ভেতরের সব ফাইল/ফোল্ডার আপনার GitHub work repository-এর root-এ upload করুন (যেখানে index.html আছে সেখানে নয়; project-এর app, build.gradle, settings.gradle, gradle.properties এবং .github ফোল্ডারসহ)।
3. GitHub repository-তে Actions tab খুলুন।
4. বাম পাশে “Build Android APK” workflow নির্বাচন করুন।
5. “Run workflow” চাপুন। অথবা main/master branch-এ push করলে workflow স্বয়ংক্রিয়ভাবে চলবে।
6. Build সফল হলে workflow run-এর নিচে Artifacts থেকে OfficeTasks-debug-apk ডাউনলোড করুন।
7. ZIP extract করে app-debug.apk Android ফোনে পাঠিয়ে ইনস্টল করুন। অজানা উৎস থেকে ইনস্টল করার অনুমতি চাইলে শুধু নিজের তৈরি APK-এর জন্য অনুমতি দিন।

Android Studio পদ্ধতি
1. Android Studio ইনস্টল করুন এবং Android SDK Platform 35 ও JDK 17 রাখুন।
2. OfficeTasksAndroid ফোল্ডারটি Android Studio-তে Open করুন।
3. Gradle Sync শেষ হলে Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
4. APK পাওয়া যাবে: app/build/outputs/apk/debug/app-debug.apk

অ্যাপের তথ্য
- Package: com.officetasks.app
- Minimum Android: Android 6.0 (API 23)
- WebView-তে JavaScript ও LocalStorage চালু আছে।
- HTML-এর বিদ্যমান ডিজাইন ও কার্যকারিতা পরিবর্তন করা হয়নি।
- HTML Notification API Android WebView-তে নির্ভরযোগ্যভাবে কাজ নাও করতে পারে।
- এটি debug APK; Play Store release-এর জন্য আলাদা signed release build প্রয়োজন।
