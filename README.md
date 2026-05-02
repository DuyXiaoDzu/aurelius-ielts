# Aurelius IELTS — Landing Page

Static single-page landing tối ưu cho Google Ads campaigns.
**Stack:** Pure HTML + CSS + vanilla JS. Không có build step. Không framework.

---

## 📂 File structure

```
aurelius-ielts/
├─ index.html       # Single-file landing page (~2600 dòng, ~85KB)
├─ vercel.json      # Vercel routing + security headers
└─ README.md        # File này
```

---

## 🎯 Sections (top → bottom)

1. **Hero** — Lộ trình IELTS bài bản + score card (8.0) + 3 floating glass badges + countup stats
2. **Manifesto** — Method · Discipline · Result + signature *Aurelius IELTS*
3. **Bảng Vàng / Proof** — 3 student cards (initials, illustrative)
4. **Methodology** — 4 numbered steps trên cream paper + blueprint grid
5. **Courses** — 3 tier cards (Foundation / **Target featured** / Mastery)
6. **Why Aurelius** — 4 reasons (đo đếm, GV 8.0+, lớp nhỏ, mock test thật)
7. **Lead Form** — name, phone, band hiện tại/mục tiêu, deadline, note
8. **FAQ** — 7 accordion câu hỏi
9. **Footer** — brand + Mekong constellation + signature

**Tương tác đặc biệt:**
- Sticky CTA bottom-right "Kiểm tra năng lực miễn phí" (hiện sau 60% Hero, ẩn khi vào form)
- Back-to-top button (hiện sau 100vh scroll)
- Scroll progress bar 3px gold/red
- Mouse parallax 3 orbs với depth khác nhau
- Hero card 3D tilt theo cursor
- Gold flecks + Footer constellation phản ứng cursor proximity

---

## 📨 PHẦN 1 — Form điền xong → đi đâu?

Hiện tại form chỉ log vào console + lưu localStorage. **Phải wire backend trước khi chạy ads** vì không thì leads bị mất.

### Lựa chọn A — **Formspree** (dễ nhất, 5 phút setup) ⭐ recommend cho launch nhanh

1. Đăng ký free tại [formspree.io](https://formspree.io) (free tier: 50 submissions/tháng)
2. Tạo form mới → copy endpoint dạng `https://formspree.io/f/abcd1234`
3. Trong `index.html`, tìm `<form class="form-card" id="lead-form" novalidate>` và sửa thành:
   ```html
   <form class="form-card" id="lead-form" action="https://formspree.io/f/abcd1234" method="POST" novalidate>
   ```
4. Trong JS submit handler (cuối file `<script>`), thay block hiện tại bằng:
   ```js
   leadForm.addEventListener('submit', function(e) {
     e.preventDefault();
     var formData = new FormData(leadForm);
     fetch(leadForm.action, {
       method: 'POST',
       body: formData,
       headers: { 'Accept': 'application/json' }
     }).then(function(r) {
       if (r.ok) {
         document.getElementById('lf-success').classList.add('is-show');
         leadForm.querySelector('button[type=submit]').disabled = true;
         leadForm.querySelector('button[type=submit]').textContent = '✓ Đã gửi — Aurelius sẽ liên hệ trong 24h';
         leadForm.querySelectorAll('input, select, textarea').forEach(function(el) { el.disabled = true; });
         if (window.gtag) gtag('event', 'lead_submit');
       } else {
         alert('Có lỗi gửi form. Vui lòng gọi hotline 0888 333 444.');
       }
     }).catch(function() {
       alert('Mất kết nối. Vui lòng gọi hotline 0888 333 444.');
     });
   });
   ```
5. Formspree tự gửi email cho mỗi lead vào email đăng ký. Có thể connect Slack / Telegram / Google Sheets qua Formspree dashboard.

### Lựa chọn B — **Google Sheets webhook** (free, unlimited, tự host data)

1. Mở [Google Sheets](https://sheets.google.com) → tạo file mới tên `Aurelius Leads`
2. Hàng đầu: cột A=Timestamp, B=Name, C=Phone, D=Band Now, E=Band Target, F=Deadline, G=Note
3. Extensions → Apps Script. Paste:
   ```js
   function doPost(e) {
     const sheet = SpreadsheetApp.getActiveSheet();
     const data = JSON.parse(e.postData.contents);
     sheet.appendRow([
       new Date(),
       data.name || '',
       data.phone || '',
       data.band_now || '',
       data.band_target || '',
       data.deadline || '',
       data.note || ''
     ]);
     return ContentService.createTextOutput(JSON.stringify({ ok: true }))
       .setMimeType(ContentService.MimeType.JSON);
   }
   ```
4. Deploy → New Deployment → Type: Web app → Execute as: Me → Who has access: Anyone → Deploy → copy URL dạng `https://script.google.com/.../exec`
5. Trong JS submit handler, sửa thành:
   ```js
   fetch('https://script.google.com/.../exec', {
     method: 'POST',
     body: JSON.stringify(data)
   }).then(function() { /* show success */ });
   ```
   (Lưu ý: vì là cross-origin, dùng `mode: 'no-cors'` hoặc handle CORS phía Apps Script.)

### Lựa chọn C — **Vercel Serverless + Telegram bot** (instant phone notification)

1. Tạo Telegram bot qua [@BotFather](https://t.me/botfather) → lấy token
2. Lấy chat ID của mình: nhắn cho bot 1 tin → mở `https://api.telegram.org/bot<TOKEN>/getUpdates` → tìm `chat.id`
3. Tạo file `api/lead.js` trong project:
   ```js
   export default async function handler(req, res) {
     if (req.method !== 'POST') return res.status(405).end();
     const lead = req.body;
     const text = `🆕 *Aurelius Lead*\n\n*Tên:* ${lead.name}\n*SĐT:* ${lead.phone}\n*Band hiện tại:* ${lead.band_now || '—'}\n*Band mục tiêu:* ${lead.band_target}\n*Deadline:* ${lead.deadline || '—'}\n*Ghi chú:* ${lead.note || '—'}`;
     await fetch(`https://api.telegram.org/bot${process.env.TG_TOKEN}/sendMessage`, {
       method: 'POST',
       headers: { 'content-type': 'application/json' },
       body: JSON.stringify({ chat_id: process.env.TG_CHAT, text, parse_mode: 'Markdown' })
     });
     res.status(200).json({ ok: true });
   }
   ```
4. Trên Vercel project → Settings → Environment Variables: `TG_TOKEN` + `TG_CHAT`
5. Trong JS submit handler:
   ```js
   fetch('/api/lead', {
     method: 'POST',
     headers: { 'content-type': 'application/json' },
     body: JSON.stringify(data)
   });
   ```
6. **Kết quả:** mỗi lead xong, điện thoại anh kêu Telegram trong 1 giây.

**Recommendation:** dùng **Lựa chọn A (Formspree)** cho launch ngay → upgrade lên **Lựa chọn C (Telegram)** sau 1-2 tuần khi có volume.

---

## 🚀 PHẦN 2 — Deploy Vercel chi tiết (step-by-step)

### Cách 1 — qua **GitHub + Vercel UI** (recommend cho lần đầu)

#### Bước 1: Push code lên GitHub
```bash
cd "d:/Yii Brain/aurelius-ielts"
git init
git add .
git commit -m "init: Aurelius IELTS landing page"
```

Tạo repo mới trên GitHub.com (private cũng được):
- Tên: `aurelius-ielts`
- Description: "Aurelius IELTS landing page"
- KHÔNG tick "Add README" (đã có sẵn)

Sau khi tạo xong, GitHub hiện lệnh push:
```bash
git remote add origin https://github.com/YOUR_USERNAME/aurelius-ielts.git
git branch -M main
git push -u origin main
```

#### Bước 2: Import vào Vercel
1. Vào [vercel.com](https://vercel.com) → đăng nhập (sign-in with GitHub)
2. Trang chủ → **"Add New..."** → **"Project"**
3. Chọn repo `aurelius-ielts` từ list → **Import**
4. Configure Project:
   - **Project Name:** `aurelius-ielts` (mặc định OK)
   - **Framework Preset:** chọn **"Other"**
   - **Root Directory:** `./` (mặc định OK)
   - **Build Command:** để trống
   - **Output Directory:** `./`
   - **Install Command:** để trống
5. **Deploy** → đợi ~30 giây

Kết thúc anh có URL dạng: `https://aurelius-ielts.vercel.app`

#### Bước 3: Custom domain (tùy chọn)
Nếu có domain riêng (vd `aureliusielts.com`):
1. Project → Settings → Domains → Add `aureliusielts.com`
2. Vercel show 2 DNS records (A record + CNAME) → add vào DNS provider của domain
3. Đợi 5-30 phút propagate → SSL cert auto cấp

### Cách 2 — qua **Vercel CLI** (nhanh cho techie)

```bash
# Install CLI 1 lần
npm i -g vercel

# Deploy từ folder
cd "d:/Yii Brain/aurelius-ielts"
vercel

# Lần đầu CLI sẽ hỏi:
# ? Set up and deploy "~/aurelius-ielts"? → Y
# ? Which scope? → chọn account
# ? Link to existing project? → N
# ? What's your project's name? → aurelius-ielts
# ? In which directory is your code located? → ./
# ? Want to modify these settings? → N

# Sau lần đầu, mỗi lần update code chỉ cần:
vercel --prod
```

### Bước 4: Auto-deploy mỗi khi sửa code
Cách 1 (GitHub): mọi `git push` lên main = Vercel auto deploy. Không cần làm gì thêm.

Cách 2 (CLI): chạy `vercel --prod` sau mỗi update.

---

## 🎯 PHẦN 3 — Trước khi chạy Google Ads

### Cài Google Analytics 4 (GA4)

Trong file `index.html`, tìm `</head>`. Add NGAY TRƯỚC:
```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Lấy `G-XXXXXXXXXX` từ [analytics.google.com](https://analytics.google.com) → Admin → Data Streams → Web.

### Cài Google Ads conversion tracking

1. Trong Google Ads → Tools → Conversions → New conversion → Website
2. Conversion name: `Lead Form Submit`
3. Category: **Submit lead form**
4. Value: `Don't use a value` (hoặc set giá trị estimate / lead)
5. Lấy 2 đoạn snippet:
   - **Global site tag** — paste vào `<head>` (cùng chỗ GA4, hoặc gộp)
   - **Event snippet** — paste vào JS submit handler, sau khi success:

   ```js
   // Sau khi form submit thành công, fire conversion
   if (window.gtag) {
     gtag('event', 'conversion', {
       'send_to': 'AW-XXXXXXX/abcDEFghi'
     });
   }
   ```

### Replace placeholder thật trước khi chạy ads

| File | Tìm | Sửa thành |
|---|---|---|
| `index.html` Footer | `0888 333 444` | Số hotline thật |
| `index.html` Footer | `hello@aureliusielts.com` | Email thật |
| `index.html` Footer | `Quận 1 · TP. Hồ Chí Minh` | Địa chỉ thật |
| `index.html` Hero stats | `500+` / `6+` / `8.0` | Số thật (nếu khác) |
| `index.html` Bảng Vàng | `L. M. A.` etc | Initial học viên thật (có consent) hoặc giữ illustrative |
| `index.html` `<title>` | OK | Có thể tinh chỉnh thêm keyword |
| `index.html` `<meta description>` | OK | Có thể tinh chỉnh thêm CTA |

### Test trước khi go live
- [ ] Chrome DevTools mobile view 375px (iPhone SE) — layout không vỡ
- [ ] Submit form thử 3 lần → check email/sheet/telegram nhận được
- [ ] Click sticky CTA + back-top button — scroll mượt
- [ ] Check tất cả link nav (Phương pháp, Khóa học, Học viên, FAQ) — anchor đúng
- [ ] Lighthouse audit (Chrome DevTools → Lighthouse) — Performance > 85, Accessibility > 90
- [ ] Test trên 3G slow throttle — load < 4s
- [ ] [PageSpeed Insights](https://pagespeed.web.dev) check sau khi deploy

---

## 🛠 Tinh chỉnh thêm sau khi launch

**Tracking nâng cao:**
- Add Microsoft Clarity (free heatmap + session recording)
- Add Facebook Pixel nếu chạy Meta Ads
- A/B test hero H1 / CTA copy bằng Vercel Edge Config

**SEO:**
- Add `sitemap.xml` + `robots.txt`
- Add JSON-LD schema (Course, Organization, FAQPage)
- Backlinks từ blog / forum tiếng Việt

**Mobile-first improvements:**
- Tap-to-call button số hotline (mobile only)
- Mobile menu drawer cho nav
- Reduce hero animation cost trên slow devices

---

## 💡 Gotchas

- Google Fonts CDN: nếu user ở China cần CDN khác (cdn.bootcss.com) — hiện tại Việt Nam OK
- Form submission: localStorage fallback chỉ là backup — **PHẢI** wire backend thật trước khi ads
- Phone number `0888 333 444` là placeholder — sửa hết các chỗ trước launch
- Sticky CTA chỉ hiện trên desktop+mobile sau scroll 60% Hero — kiểm tra lại nếu Hero ngắn

---

## 📞 Cần help

- Vercel docs: https://vercel.com/docs
- Formspree docs: https://help.formspree.io
- GA4 setup: https://support.google.com/analytics/answer/9304153
- Google Ads conversion: https://support.google.com/google-ads/answer/6095821

---

© 2026 Aurelius IELTS — Personal project.
