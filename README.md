<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ریاضی هشتم - دبیرستان فدک</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* استایل‌های اصلی */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Tahoma, sans-serif; }
        body { background: #f0f8ff; color: #333; line-height: 1.6; direction: rtl; padding: 20px; }
        .header { background: linear-gradient(135deg, #1a237e, #283593); color: white; padding: 25px; text-align: center; border-radius: 15px; margin-bottom: 20px; }
        .logo { display: flex; align-items: center; justify-content: center; gap: 15px; margin-bottom: 15px; }
        .logo i { font-size: 2.5rem; color: #4CAF50; background: white; padding: 15px; border-radius: 50%; }
        .chapters { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px; margin: 20px 0; }
        .chapter { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border-top: 5px solid #3498db; }
        .chapter:nth-child(2n) { border-color: #9b59b6; }
        button { background: #3498db; color: white; border: none; padding: 10px 20px; border-radius: 5px; margin-top: 10px; width: 100%; cursor: pointer; }
        .footer { background: #2c3e50; color: white; padding: 25px; border-radius: 10px; margin-top: 30px; text-align: center; }
        .credits { background: rgba(255,255,255,0.1); padding: 15px; border-radius: 8px; margin-top: 15px; }
        @media (max-width: 768px) { .chapters { grid-template-columns: 1fr; } }
    </style>
</head>
<body>
    <header class="header">
        <div class="logo">
            <i class="fas fa-school"></i>
            <div>
                <h1>دبیرستان دخترانه فدک</h1>
                <p>ناحیه دو بندرعباس - استان هرمزگان</p>
            </div>
        </div>
        <h2>پروژه آموزشی ریاضی پایه هشتم</h2>
    </header>

    <section class="chapters">
        <div class="chapter">
            <h3><i class="fas fa-1"></i> فصل ۱: اعداد صحیح</h3>
            <p>آموزش اعداد مثبت و منفی</p>
            <button onclick="startLesson(1)">شروع یادگیری</button>
        </div>
        <div class="chapter">
            <h3><i class="fas fa-2"></i> فصل ۲: عددهای اول</h3>
            <p>اعداد اول و تجزیه</p>
            <button onclick="startLesson(2)">شروع یادگیری</button>
        </div>
        <div class="chapter">
            <h3><i class="fas fa-3"></i> فصل ۳: چندضلعی‌ها</h3>
            <p>زاویه و اشکال هندسی</p>
            <button onclick="startLesson(3)">شروع یادگیری</button>
        </div>
        <div class="chapter">
            <h3><i class="fas fa-4"></i> فصل ۴: جبر و معادله</h3>
            <p>عبارت جبری و معادله</p>
            <button onclick="startLesson(4)">شروع یادگیری</button>
        </div>
    </section>

    <footer class="footer">
        <h3><i class="fas fa-graduation-cap"></i> پروژه آموزشی ریاضی هشتم</h3>
        <p>سال تحصیلی ۱۴۰۳-۱۴۰۴</p>
        
        <div class="credits">
            <p><strong>تهیه کننده:</strong> ریحانه ساکی</p>
            <p><strong>دبیر راهنما:</strong> سرکار خانم قسوریان</p>
            <p><strong>آموزش و پرورش استان هرمزگان، ناحیه دو بندرعباس</strong></p>
            <p><strong>دبیرستان دخترانه فدک</strong></p>
        </div>
        
        <p style="margin-top: 15px; font-size: 0.9rem; opacity: 0.8;">
            © کلیه حقوق این پروژه آموزشی محفوظ است
        </p>
    </footer>

    <script>
        function startLesson(chapter) {
            alert(`فصل ${chapter} شروع شد!\n\nدر نسخه کامل:\n• ویدیوی آموزشی نمایش داده می‌شود\n• آزمون برگزار می‌شود\n• تمرین‌ها حل می‌شوند`);
        }
        
        // نمایش پیام خوشامد
        window.onload = function() {
            console.log("سایت ریاضی هشتم دبیرستان فدک بارگذاری شد");
        };
    </script>
</body>
</html># -
