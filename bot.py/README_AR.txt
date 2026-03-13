FXZZ Discord Bot

هذا المشروع جاهز لتشغيل بوت ديسكورد يرسل رسالة المتجر مع زر مباشر.

الملفات:
- bot.py
- requirements.txt
- start.bat

مهم جداً:
التوكن الذي أرسلته سابقاً صار مكشوف، لذلك لازم تسوي له Reset من Discord Developer Portal
ثم تستخدم التوكن الجديد فقط.

طريقة التشغيل:
1) ثبت Python
2) افتح CMD داخل المجلد
3) اكتب:
   pip install -r requirements.txt
4) شغل البوت بأحد الطريقتين:

الطريقة 1:
- افتح bot.py
- بدّل:
  PUT_YOUR_NEW_TOKEN_HERE
  بالتوكن الجديد

الطريقة 2:
- في CMD اكتب:
  set DISCORD_BOT_TOKEN=PUT_YOUR_NEW_TOKEN_HERE
  python bot.py

أوامر البوت:
- !متجر
- !shop
- !ارسال_المتجر
- !sendshop
- /shop
- /sendshop

تعديل الروم المحدد:
داخل bot.py غير:
ANNOUNCE_CHANNEL_ID = 0
إلى آيدي الروم.

إذا عندك رابط شعار مباشر:
غير:
SHOP_LOGO_URL = ""
إلى رابط الصورة.
