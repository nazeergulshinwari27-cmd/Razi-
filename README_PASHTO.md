# Nazeer Messenger

دا د WhatsApp په څېر د پیغامونو او عامه پوسټونو د لومړنۍ بشپړې پروژې سرچینه ده.

## امکانات
- د کارن ثبت‌نام او ننوتل
- د دوو کاروونکو ترمنځ شخصي متن پیغامونه
- د عامه پیغامونو/پوسټونو فیډ
- د پیغامونو او پوسټونو لایک
- د پوسټونو تبصرې او د پیغام Reply
- د عکس او غږیز فایل پورته کول
- د WebSocket له لارې د پیغام خبرتیا
- SQLite ډیټابېس
- د موبایل او کمپیوټر لپاره Responsive ډیزاین

## د کمپیوټر له لارې چلول

1. Python 3.10 یا نوې نسخه نصب کړئ.
2. د پروژې فولډر خلاص کړئ.
3. Terminal/CMD کې دا ولیکئ:

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

Linux/macOS:
```bash
source .venv/bin/activate
```

4. کتابتونونه نصب کړئ:

```bash
pip install -r requirements.txt
```

5. Backend د پروژې له اصلي فولډر څخه وچلوئ:

```bash
uvicorn backend.main:app --reload
```

6. په براوزر کې `frontend/index.html` خلاص کړئ. که براوزر د فایل د پرانیستلو محدودیت ولري، د frontend فولډر د ساده static server له لارې وچلوئ.

Backend API:
- `http://127.0.0.1:8000`
- API اسناد: `http://127.0.0.1:8000/docs`

## د Frontend د API پته بدلول
په براوزر کې Developer Console کې:

```javascript
localStorage.setItem("nazeer_api", "http://127.0.0.1:8000");
```

بیا پاڼه Refresh کړئ.

## مهم امنیتي یادښتونه
دا نسخه د زده‌کړې او لومړنۍ ازموینې لپاره ده، نه د عامو خلکو لپاره چمتو production خدمت:
- د خپرولو مخکې `NAZEER_SECRET_KEY` په قوي او پټ ارزښت بدل کړئ.
- د CORS اجازه باید یوازې خپل frontend domain ته محدوده شي.
- د HTTPS، rate limiting، spam/reporting، account recovery، moderation، backup او د فایلونو antivirus scanning سیستمونه ورزیات کړئ.
- د تولید لپاره SQLite پر ځای PostgreSQL غوره دی، په ځانګړي ډول د ډېرو هممهاله کاروونکو لپاره.
- د WebSocket پیغامونه دلته یوازې د وصل شوو کاروونکو لپاره خبرتیا ده؛ پیغامونه په SQLite کې ساتل کېږي او د بیا نښلېدو پر مهال له API څخه لوستل کېږي.
- د فایلونو د ساتلو لپاره په Render کې persistent disk یا object storage ته اړتیا ده؛ د عادي ephemeral disk فایلونه د redeploy پر مهال له منځه تللی شي.
- د دې نسخې د عامه پوسټونو لایک او تبصرې کار کوي؛ د خصوصي پیغامونو لایک هم کار کوي.
- د voice message ثبت د براوزر مایکروفون اجازه غواړي؛ په production کې HTTPS ضروري دی.

## اوسني محدودیتونه
- د ګروپي چیټ، ویډیو، end-to-end encryption، read receipts، push notifications او د حساب بېرته ترلاسه کولو سیستم لا نه دي پکې شامل.
- د پیغام د reply لپاره اصلي پیغام ID ساتل کېږي، خو په UI کې د اصلي پیغام بشپړ quote لا نه ښکاري.


## د ګڼو کاروونکو لپاره
د DATABASE_URL له لارې PostgreSQL هم کارولای شئ. د Dockerfile او docker-compose.yml فایلونه هم ورزیات شوي دي. د ګڼو سرورونو لپاره Redis Pub/Sub لا جلا پراختیا غواړي؛ بشپړ تفصیل په SCALING_GUIDE_PASHTO.md کې ولولئ.
