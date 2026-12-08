# pdai_calculator

Калькулятор PDAI (индекс тяжести пузырчатки) на сайте skinlabpro.uz: React 19 + Vite, четыре языка (ru, en, uz, kk — каракалпакский кириллицей), статичная SEO-мета через пререндер. Служба: работает на сервере, возвращаемся при сбое сертификата или оплаты.

## Где что

- Приложение — `pdai-calculator/` (`src/`, `scripts/prerender.mjs`, `seo.config.js` — один источник SEO-меты для пререндера и `SEOHead.jsx`; `nginx/`, `docker-compose.yml`, `init-letsencrypt.sh`).
- Записки, планы, порядок работы с сервером — `docs/superpowers/`; заметки о выкатке — `pdai-calculator/DEPLOY.md`.
- CI — `.github/workflows/deploy.yml`: сборка на GitHub, образ отправляется на сервер; запуск — пуш в `main` или вручную.
- Ствол — `main` на `Meta-Psy/pdai_calculator`.

## Как проверить

В `pdai-calculator/`: `npm test` (Vitest), `npm run lint`, `npm run build` (сборка + пререндер `dist/{ru,en,uz,kk}/index.html` и `sitemap.xml`).

## Что лежит вне папки

- Сервер: ssh-имя `pdai` (пользователь без root), приложение в `~/app`, сертификаты certbot рядом; старый каталог под root оставлен как откат.
- Подтверждение сайта в Яндекс.Вебмастере и Google Search Console — мета-метод (токены в `seo.config.js`).

## Правила этого проекта

- Ствол всегда целый: правки через ветку и PR, сливает Alex.
- Пуш в `main` сразу выкатывает на прод — сливать только проверенное.
- Сборка образа — только в CI, никогда на сервере (на нём около 1 ГБ памяти).
- SEO-мета только статичная из пререндера: nginx отдаёт `index.html` на любой путь, верификаторы JS не исполняют.

## Оговорки

- Рабочая копия стоит на `chore/phase-e-pdai-deploy-prune` с невлитым коммитом (gitignore `node_modules`); локальный `main` отстаёт от `origin/main` на 1 коммит; последняя правка ствола — 2026-06-04.
- Запись памяти местами устарела: пишет «CI деплоит только master», старый путь `/root/pdai_calc` и путь `C:\Users\Alex\pdai_calculator`.
- Отложено: перезагрузка сервера ради обновления ядра и полный `apt upgrade`.
