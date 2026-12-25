# হিমুর পাঠশালা — Alpha (GitHub Pages)

Testing v462 shell + content-এর standalone কপি। Blogger/Cloudflare-নির্ভর নয়;
সব পথ relative, তাই project Pages (`/<repo>/`) ও root — দুটোতেই চলবে।

## প্রকাশ
1. GitHub-এ repo তৈরি করুন (যেমন `himurpathshala-alpha`), এই ফোল্ডারের সব ফাইল root-এ আপলোড করুন।
2. Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save।
3. ঠিকানা হবে `https://<username>.github.io/himurpathshala-alpha/`

## নোট
- Alpha বলে `noindex` + `robots.txt` Disallow — মূল সাইটের SEO-র সঙ্গে দ্বন্দ্ব হবে না।
- যোগাযোগ ফর্ম Blogger ব্যাকএন্ড ছাড়া mailto দিয়ে ইমেইল অ্যাপ খোলে।
- PWA আইকন এখনো Cloudflare PWA প্রজেক্ট থেকে আসে; manifest স্থানীয়।
- আপডেট: testing-এ নতুন সংস্করণ এলে `build-alpha-github.py` আবার চালিয়ে পুরো ফোল্ডার বদলে দিন।
