# Эльбрус — сайт на GitHub Pages

Сайт (`public/`) публикуется на GitHub Pages через GitHub Actions. Заявки уходят в Telegram через
отдельный приёмник — Cloudflare Worker (`worker/`). Токен бота хранится только в секретах Worker.

```
public/            сайт (index.html, config.js, .nojekyll)
worker/index.js    приёмник заявок (Cloudflare Worker, бесплатно)
wrangler.toml      настройки Worker (замените USERNAME)
lib/send.js        общая логика: валидация, антиспам, отправка в Telegram
.github/workflows/deploy-pages.yml   автопубликация сайта
server/, api/, start.bat, vercel.json   прежние варианты запуска (локально / Vercel) — сохранены
```

## 1. Загрузка проекта в GitHub
1. На github.com: **New repository** → имя **my-website** → Public → Create (без README).
2. Распакуйте ZIP. Папка `my-website` внутри — это содержимое репозитория.
3. Самый простой способ: на странице пустого репозитория нажмите **uploading an existing file** и
   перетащите ВСЁ содержимое папки, включая скрытую папку `.github` (на Windows: Проводник → Вид →
   «Скрытые элементы»). Нажмите **Commit changes**.
   Либо через терминал в папке проекта:
   ```
   git init && git add . && git commit -m "Elbrus site"
   git branch -M main
   git remote add origin https://github.com/USERNAME/my-website.git
   git push -u origin main
   ```
   Проверьте, что в репозитории есть `.github/workflows/deploy-pages.yml` и `public/.nojekyll`.

## 2. Включение GitHub Pages
1. Репозиторий → **Settings → Pages**.
2. **Build and deployment → Source: GitHub Actions**.
3. Вкладка **Actions** → «Deploy site to GitHub Pages» → дождитесь зелёной галочки
   (если не стартовал сам — **Run workflow**).
4. Сайт: `https://USERNAME.github.io/my-website/`

## 3. Заявки в Telegram
Токен бота и Chat ID вписаны в `public/config.js`, заявки уходят напрямую в Telegram из браузера — ничего
настраивать не нужно. Важно: перед отправкой откройте своего бота в Telegram и нажмите **Start**.
В некоторых сетях (РФ без VPN) api.telegram.org может быть недоступен — тогда см. **SETUP-TELEGRAM.md**
(Cloudflare Worker: заявки пойдут через него, а токен можно будет убрать из `config.js`).

## Локальный запуск (как раньше)
`start.bat` или `npm start` → http://localhost:3000 (нужен `.env`, см. `.env.example`).
Файл `.env` в GitHub не загружайте (он в `.gitignore`).
