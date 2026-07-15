# মোবাইল থেকে GitHub Actions দিয়ে APK তৈরি

1. GitHub.com-এ লগইন করে **New repository** চাপুন।
2. Repository name দিন: `PredictionLotteryBD`
3. Visibility হিসেবে **Private** নির্বাচন করতে পারেন।
4. **Create repository** চাপুন।
5. এই ZIP extract করুন।
6. Repository-তে **Add file → Upload files** খুলুন।
7. Extract করা project-এর ভেতরের সব file/folder upload করুন।
   `.github` folder-টিও অবশ্যই upload হতে হবে।
8. **Commit changes** চাপুন।
9. Repository-এর **Actions** tab খুলুন।
10. **Build Android APK** workflow নির্বাচন করুন।
11. Push-এর পরে build নিজে শুরু না হলে **Run workflow → Run workflow** চাপুন।
12. সবুজ check mark হলে workflow run খুলুন।
13. নিচে **Artifacts** অংশে `PredictionLotteryBD-debug-apk` চাপুন।
14. Download করা ZIP extract করলে `app-debug.apk` পাবেন।
15. APK খুলে Android-এর **Install unknown apps** অনুমতি দিন এবং Install চাপুন।

গোপনীয়তা:
- কোনো Facebook token, bKash PIN, OTP, password বা ব্যক্তিগত secret GitHub repository-তে upload করবেন না।
- APK debug-signed হবে; ব্যক্তিগত ব্যবহারের জন্য install করা যাবে।
