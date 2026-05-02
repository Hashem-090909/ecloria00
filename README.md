# ECLORIA — المقتنيات التاريخية والأزياء النادرة

> متجر أردني متخصص في الأزياء التاريخية الأصلية والمقتنيات النادرة

---

## رفع المشروع على GitHub Pages — خطوات بسيطة

### الخطوة 1: أنشئ الـ Repository

1. اذهب إلى [github.com/new](https://github.com/new)
2. اختر اسماً للـ repo (مثل `ecloria`)
3. اتركه **Public**
4. اضغط **Create repository**

### الخطوة 2: ارفع الملفات

افتح terminal وشغّل:

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ecloria.git
git push -u origin main
```

> استبدل `YOUR_USERNAME` باسم مستخدمك و `ecloria` باسم الـ repo.

### الخطوة 3: أضف مفتاح Groq كـ Secret

1. في الـ repo اذهب إلى: **Settings → Secrets and variables → Actions**
2. اضغط **New repository secret**
3. اسم السر: `VITE_GROQ_API_KEY`
4. القيمة: مفتاحك من [console.groq.com](https://console.groq.com) (مجاني)

### الخطوة 4: فعّل GitHub Pages

1. اذهب إلى: **Settings → Pages**
2. تحت **Source** اختر: **GitHub Actions**
3. خلاص!

### الخطوة 5: انشر

- ادفع أي تعديل على branch `main` → الموقع ينشر تلقائياً
- أو اضغط **Actions → Deploy to GitHub Pages → Run workflow**

🌐 موقعك سيكون على: `https://YOUR_USERNAME.github.io/ecloria/`

---

## Tech Stack

- React 18 + TypeScript + Vite
- Tailwind CSS + Lucide Icons
- Groq AI (Llama 4) — مباشر من المتصفح
- GitHub Pages + GitHub Actions

---

## تطوير محلي

```bash
cp .env.example .env
# أضف VITE_GROQ_API_KEY في ملف .env
pnpm install
pnpm dev
```

---

*Designed by هاشم (Hashim)*
