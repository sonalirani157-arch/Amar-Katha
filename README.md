# আমার খাতা: APK বানানোর নিয়ম

## উপায় ১: GitHub দিয়ে (কম্পিউটারে কিছু ইনস্টল করতে হবে না)
1. github.com-এ অ্যাকাউন্ট খুলে একটি নতুন **private** repository বানান।
2. এই ফোল্ডারের সব ফাইল আপলোড করুন। ফোল্ডারের গঠন একই রাখুন।
   `.github` লুকানো ফোল্ডার। আপলোড না হলে "Add file > Create new file"-এ
   `.github/workflows/apk.yml` নাম লিখে ভেতরের লেখা পেস্ট করুন।
3. **Actions** ট্যাবে "Build APK" খুলুন। নিজে শুরু না হলে "Run workflow" চাপুন।
4. সবুজ টিক এলে নিচের **amar-khata-apk** ডাউনলোড করে zip খুলুন।
5. `app-debug.apk` ফোনে পাঠিয়ে খুলুন, "Install unknown apps" অনুমতি দিন।

## উপায় ২: নিজের কম্পিউটারে
Node.js 22, JDK 21 আর Android Studio ইনস্টল করে:

    npm install
    npx cap add android
    npx cap open android

Android Studio-তে **Build > Build APK(s)** চাপুন।

## জেনে রাখুন
- ডেটা শুধু ওই ফোনে থাকে। অ্যাপ মুছলে বা ডেটা ক্লিয়ার করলে সব হারাবে। ব্যাকআপ ব্যবস্থা নেই।
- অনলাইন অ্যাপে রাখা হিসাব এখানে আসবে না।
- এটি পরীক্ষামূলক (debug) APK। Play Store-এ দিতে হলে সাইন করা release build লাগবে।
- কোড বদলাতে হলে `www/index.html` সম্পাদনা করুন।
- debug APK প্রতিবার নতুন চাবিতে সাইন হতে পারে। GitHub থেকে নতুন APK আপডেট হিসেবে না বসলে
  পুরোনোটি মুছতে হবে, তাতে ডেটাও মুছে যাবে।
