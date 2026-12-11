IslamicLife Android APK Build Package

এই ZIP-এ সর্বশেষ IslamicLife HTML এবং বিনামূল্যের GitHub Actions build workflow আছে।
এটি নিজে APK নয়। GitHub-এর cloud runner Android project তৈরি করে debug APK বানাবে।

ধাপ:
1) GitHub-এ একটি নতুন repository তৈরি করো। Private রাখা যায়।
2) এই ZIP extract করে ভেতরের সব ফাইল repository-তে upload করো (ফোল্ডারের ভেতরের .github ফোল্ডারসহ)।
3) GitHub repository > Actions খুলে “Build IslamicLife APK” নির্বাচন করো।
4) “Run workflow” চাপো এবং build শেষ হওয়া পর্যন্ত অপেক্ষা করো।
5) সফল হলে Actions-এর ওই run-এর Artifacts থেকে “IslamicLife-debug-apk” ZIP ডাউনলোড করো।
6) ZIP extract করে app-debug.apk ফোনে ইনস্টল করো। Android চাইলে এই উৎস থেকে install permission দিতে হবে।

নোট:
- এটি debug APK; Play Store release নয়।
- APK-টি install করে পরীক্ষা না করা পর্যন্ত সবার কাছে বিতরণ কোরো না।
- Firebase-এর security rules এবং sign-in/Firestore বাস্তবে পরীক্ষা করতে হবে।
- Android WebView-এ browser speech recognition/auto voice সব ডিভাইসে সমানভাবে কাজ নাও করতে পারে।
- Firebase config-এর API key Web SDK config; কখনো service-account private key এখানে যোগ করবে না।
