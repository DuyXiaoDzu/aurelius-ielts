# 🚀 QUICK DEPLOY — copy-paste guide

> Em đã làm xong: git init + commit + .gitignore. **Vercel CLI v53 đã cài global**.
> Còn lại = anh login + 1 lệnh.

---

## 🟢 CÁCH 1 — Vercel CLI (NHANH NHẤT, không cần GitHub)

### Bước 1: Login Vercel (1 lần duy nhất)
Mở **PowerShell** hoặc **Git Bash**, paste:
```bash
cd "d:/Yii Brain/aurelius-ielts"
vercel login
```

→ Chọn **"Continue with GitHub"** (hoặc Google) → browser tự mở → confirm → quay lại terminal.

### Bước 2: Deploy
```bash
vercel
```

CLI sẽ hỏi:
```
? Set up and deploy "d:\Yii Brain\aurelius-ielts"? [Y/n]   → ENTER (yes)
? Which scope do you want to deploy to?                    → chọn account của anh
? Link to existing project? [y/N]                          → N (ENTER)
? What's your project's name? aurelius-ielts               → ENTER (giữ tên)
? In which directory is your code located? ./              → ENTER
? Want to modify these settings? [y/N]                     → N (ENTER)
```

→ Đợi 30 giây → CLI in URL preview dạng `https://aurelius-ielts-xxx.vercel.app`

### Bước 3: Deploy production
```bash
vercel --prod
```
→ Có URL chính thức `https://aurelius-ielts.vercel.app`

### Bước 4 (sau này): Update code
Mỗi khi sửa `index.html`:
```bash
vercel --prod
```
1 lệnh thôi, push thẳng. Không cần GitHub.

---

## 🟡 CÁCH 2 — GitHub + Vercel UI (chậm hơn 1 chút, nhưng auto-deploy)

### Bước 1: Tạo repo trên GitHub
1. Mở [github.com/new](https://github.com/new)
2. Repository name: `aurelius-ielts`
3. Description: `Aurelius IELTS landing page`
4. **Private** (recommend) hoặc Public — tùy anh
5. **KHÔNG** tick "Add README", "Add .gitignore", "Choose license" (vì local đã có sẵn rồi)
6. Click **Create repository**

### Bước 2: GitHub show 2 box "Quick setup". Lấy URL phần "…or push an existing repository"

URL dạng: `https://github.com/USERNAME/aurelius-ielts.git`

### Bước 3: Paste vào terminal
```bash
cd "d:/Yii Brain/aurelius-ielts"
git remote add origin https://github.com/USERNAME/aurelius-ielts.git
git push -u origin main
```

(Lần đầu sẽ hỏi GitHub username + token. Không phải password — phải dùng [Personal Access Token](https://github.com/settings/tokens) thay password.)

### Bước 4: Import vào Vercel
1. [vercel.com/new](https://vercel.com/new) → đăng nhập với GitHub
2. Import repo `aurelius-ielts`
3. **Framework Preset:** Other
4. **Build Command:** để trống
5. **Output Directory:** `./`
6. **Deploy**

→ URL `https://aurelius-ielts.vercel.app`

### Bước 5 (sau này): Update
```bash
git add .
git commit -m "update: ..."
git push
```
Vercel auto-deploy mỗi push lên main.

---

## ⚡ KHUYẾN NGHỊ

**Nếu anh muốn launch NGAY chiều nay → Cách 1 (Vercel CLI)**
- Tổng thời gian: ~3 phút
- Không cần tạo GitHub repo
- Không cần Personal Access Token

**Nếu anh muốn version control + collaboration sau này → Cách 2 (GitHub)**
- Tổng thời gian: ~10 phút
- Mỗi `git push` auto-deploy (rất tiện)
- Code có history, có thể rollback dễ

---

## 🔥 SAU KHI DEPLOY — checklist trước khi bật Google Ads

- [ ] Test URL Vercel trên mobile (mở qua điện thoại)
- [ ] Submit form 1 lần thử → check console browser thấy log lead?
- [ ] Wire Formspree (xem `README.md` Phần 1 — Lựa chọn A) → submit lại → email anh nhận lead chưa?
- [ ] Sửa `0888 333 444` thành số thật trong `index.html` line ~1xxx (tìm `0888`)
- [ ] Sửa `hello@aureliusielts.com` thành email thật
- [ ] Add Google Analytics (xem `README.md` Phần 3)
- [ ] Add Google Ads conversion tracking
- [ ] PageSpeed Insights check: https://pagespeed.web.dev (mong > 85)
- [ ] Custom domain (nếu có) → Vercel Settings → Domains

---

## 🆘 Lỗi hay gặp

**`vercel login` → "command not found"**
→ Restart terminal sau khi `npm install -g vercel`. Hoặc thử `npx vercel login`.

**`git push` → "Authentication failed"**
→ GitHub không cho dùng password từ 2021. Phải:
1. github.com → Settings → Developer settings → Personal access tokens → Generate new token (classic)
2. Tick scope `repo` → Generate
3. Copy token, paste khi git hỏi password

**Vercel deploy thành công nhưng page trắng / 404**
→ Check `vercel.json` đúng cú pháp. Nếu xóa file đó cũng OK — Vercel auto-detect index.html.

**Mobile layout vỡ**
→ Mở DevTools → Toggle device toolbar → chọn iPhone SE 375px → check. Báo em chỗ nào vỡ.

---

## 📞 Nếu cần help từ em

Anh paste lỗi terminal vào chat — em fix tiếp được.
