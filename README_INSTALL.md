# Prediction Lottery BD — Android APK Project

## সরাসরি APK build
এই project Android Studio-তে খুলে:
1. Android Studio → Open → এই project folder নির্বাচন করুন।
2. SDK 35 ইনস্টল হতে দিন।
3. Build → Build APK(s)।
4. APK পাবেন: `app/build/outputs/apk/debug/app-debug.apk`
5. APK ফোনে কপি করে Install unknown apps অনুমতি দিয়ে ইনস্টল করুন।

## অ্যাপের আচরণ
- Domain/hosting ছাড়া local assets থেকে চলে।
- Facebook post text-এর Share button Android share sheet খুলবে।
- Facebook comment import-এর জন্য internet ও বৈধ Meta Page access token লাগবে।
- CSV import/export ও JSON backup সমর্থিত।
- Personal bKash PIN/OTP অ্যাপ নেয় না; Send Money manual workflow।
