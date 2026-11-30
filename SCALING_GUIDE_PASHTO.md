# د ډېرو کاروونکو لپاره د Nazeer Messenger د پراختیا لارښود

## په دې بسته کې زیات شوي بدلونونه
- PostgreSQL ته د بدلېدو ملاتړ د `DATABASE_URL` له لارې
- د SQLAlchemy د connection pool بنسټیز تنظیم
- Dockerfile او docker-compose.yml د PostgreSQL سره
- SQLite لا هم د محلي تمرین لپاره موجود دی

## مهم حقیقت: د کاروونکو شمېر
د کاروونکو لپاره یو ثابت تضمین شوی شمېر نشته. د هممهاله کاروونکو ظرفیت د سرور CPU/RAM، شبکې، ډیټابېس، د پیغامونو حجم، د عکسونو/غږونو اندازه او د اپ د چلولو طریقې پورې تړلی دی. تر بار ازموینې مخکې هېڅوک باید د 1,000 یا 100,000 هممهاله کاروونکو ژمنه ونه کړي.

## د اوسني کوډ مهم محدودیت
د WebSocket connection manager اوس د یوې Python پروسې په حافظه کې دی. که اپ څو worker یا څو سرورونو ته وغځول شي، د بېلابېلو سرورونو کاروونکي به په اتومات ډول د یو بل live socket خبرتیاوې و نه ویني. د production scale لپاره Redis Pub/Sub یا ورته message broker باید د WebSocket پېښو د ټولو workerونو ترمنځ د خپرولو لپاره ورزیات شي. دا برخه په دې بسته کې لا نه ده بشپړه شوې؛ نو تر هغې د څو instance/worker چلول مه فعالوئ.

## د عامه خپرولو مخکې لازمي کارونه
1. د `NAZEER_SECRET_KEY` لپاره اوږد، تصادفي او پټ ارزښت جوړول.
2. CORS یوازې د خپل رسمي ویب‌سایټ domain ته محدودول.
3. د HTTPS فعالول.
4. د Redis Pub/Sub اضافه کول او ازمویل.
5. د عکسونو او غږونو لپاره S3-compatible object storage کارول؛ د اپ محلي uploads فولډر د څو سرورونو لپاره مناسب نه دی.
6. Rate limiting، د login هڅو محدودول، د spam راپور ورکول، moderation او account recovery.
7. د Database migrations، backups او restore ازموینې.
8. د بار ازموینې (مثلاً Locust یا k6) په تدریجي ډول: 10، 50، 100، 250، 500 هممهاله اړیکې. د هرې مرحلې latency، error rate، CPU او RAM ثبتول.
9. د فایلونو لپاره د اندازې، MIME type او د حقیقي فایل محتوا تایید، malware scanning او د لاسرسي اجازې.
10. د خصوصي پیغامونو د محرمیت لپاره د encryption طرحه او امنیتي ارزونه.

## Docker له لارې د PostgreSQL سره چلول
1. Docker Desktop نصب کړئ.
2. د پروژې فولډر کې:
   `docker compose up --build`
3. API docs:
   `http://localhost:8000/docs`

د دې Docker نمونه د پرمختیا/ازموینې لپاره ده. د خپرولو مخکې د docker-compose.yml دننه د بېلګې password او secret بدل کړئ او secrets د عامه repository ته مه پورته کوئ.

## SQLite او PostgreSQL
- SQLite: د محلي تمرین او یو کوچني single-instance prototype لپاره.
- PostgreSQL: د production او د ګڼو هممهاله کاروونکو لپاره غوره بنسټ.
- PostgreSQL په خپله د نامحدود کاروونکو ضمانت نه کوي؛ د سرور ظرفیت او load testing ضروري دي.
