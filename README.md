# Project-Title
De<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MakeHub – وسيط المشاريع الرقمية</title>
    <style>
        body { font-family: 'Tahoma', sans-serif; background: #f5f7fa; margin: 0; padding: 20px; direction: rtl; }
        .container { max-width: 600px; margin: auto; background: white; border-radius: 20px; padding: 25px; box-shadow: 0 5px 20px rgba(0,0,0,0.1); }
        h1 { color: #1a2a3a; text-align: center; }
        .social-buttons { display: flex; gap: 15px; justify-content: center; margin: 20px 0; }
        .btn { display: inline-block; padding: 12px 25px; border-radius: 40px; text-decoration: none; font-weight: bold; color: white; }
        .whatsapp { background: #25D366; }
        .instagram { background: #E4405F; }
        input, select, textarea { width: 100%; padding: 12px; margin: 8px 0; border: 1px solid #ddd; border-radius: 10px; box-sizing: border-box; }
        button { background: #1a2a3a; color: white; border: none; padding: 12px; border-radius: 40px; width: 100%; font-size: 16px; cursor: pointer; }
        .footer { text-align: center; margin-top: 20px; font-size: 12px; color: #888; }
    </style>
</head>
<body>
<div class="container">
    <h1>🚀 MakeHub</h1>
    <p style="text-align:center;">وسيط ذكي للمشاريع الرقمية – عمولة بعد النجاح فقط</p>

    <div class="social-buttons">
        <a href="https://wa.me/201203171234?text=أهلاً%20بكم%20في%20MakeHub،%20أريد%20تقديم%20طلب%20مشروع" class="btn whatsapp">📱 واتساب</a>
        <a href="https://www.instagram.com/makehub_eg" class="btn instagram">📷 إنستجرام</a>
    </div>

    <hr>
    <h3>📝 تقديم طلب مشروع جديد</h3>
    <form id="projectForm">
        <input type="text" id="clientName" placeholder="الاسم كاملاً" required>
        <input type="tel" id="phone" placeholder="رقم الهاتف (واتساب)" required>
        <select id="serviceType" required>
            <option value="">اختر نوع الخدمة</option>
            <option value="برمجة وتطوير">برمجة وتطوير</option>
            <option value="تصميم جرافيك">تصميم جرافيك</option>
            <option value="كتابة محتوى">كتابة محتوى</option>
            <option value="تسويق رقمي">تسويق رقمي</option>
        </select>
        <textarea id="description" rows="4" placeholder="وصف المشروع والميزانية والموعد المطلوب..." required></textarea>
        <button type="submit">📤 إرسال الطلب</button>
    </form>
    <div id="responseMsg" style="margin-top:15px; text-align:center;"></div>
    <div class="footer">© 2025 MakeHub – خدمة الوساطة الرقمية</div>
</div>

<script>
    document.getElementById('projectForm').addEventListener('submit', async function(e) {
        e.preventDefault();
        const data = {
            name: document.getElementById('clientName').value,
            phone: document.getElementById('phone').value,
            service: document.getElementById('serviceType').value,
            description: document.getElementById('description').value,
            source: 'HTML_form'
        };
        const responseDiv = document.getElementById('responseMsg');
        responseDiv.innerHTML = '⏳ جاري الإرسال...';
        try {
            const res = await fetch('https://hook.make.com/your-webhook-id', {  // استبدل بالرابط الحقيقي
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(data)
            });
            if (res.ok) {
                responseDiv.innerHTML = '✅ تم استلام طلبك! سنتواصل معك خلال 24 ساعة عبر واتساب.';
                document.getElementById('projectForm').reset();
            } else {
                responseDiv.innerHTML = '❌ حدث خطأ، حاول مرة أخرى لاحقاً.';
            }
        } catch (err) {
            responseDiv.innerHTML = '❌ فشل الاتصال بالخادم.';
        }
    });
</script>
</body>
</html>scription
