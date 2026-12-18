MASHINKA CLIENT — САЙТ (СТАРТОВА ВЕРСІЯ)

ЯК ЗАВАНТАЖИТИ НА GITHUB:
1. Розпакуй ZIP.
2. Відкрий свій репозиторій mashinka-client-site.
3. Натисни Add file -> Upload files.
4. Перетягни ВСІ файли та папки з розпакованої папки MashinkaClientWebsite
   у вікно браузера. Важливо: index.html має лежати в корені репозиторію,
   а не всередині додаткової вкладеної папки.
5. Унизу натисни Commit changes.

ЯК ОПУБЛІКУВАТИ НА CLOUDFLARE PAGES:
1. Cloudflare Dashboard -> Workers & Pages -> Create -> Pages.
2. Import an existing Git repository -> підключи GitHub.
3. Вибери mashinka-client-site.
4. Framework preset: None.
5. Build command залиш порожнім.
6. Build output directory: /
7. Натисни Save and Deploy.

Кнопка Download поки неактивна навмисно: не публікуємо файл клієнта,
доки не буде готової та перевіреної збірки.

Якщо хочеш замінити картинку-прев'ю, заміни assets/client-preview.png
на власний скриншот, залишивши таку саму назву.
