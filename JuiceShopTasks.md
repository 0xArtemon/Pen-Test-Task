# OWASP Juice Shop: Проходження базових челенджів з веб-безпеки

Цей звіт описує локальний запуск та проходження ключових вразливостей у навмисно вразливому веб-додатку **OWASP Juice Shop** (Node.js, Express, Angular), а також додаткового челенджу.

---

## Підготовка та локальний запуск (Setup)

Для ізольованого та швидкого розгортання додатку використовується Docker.

1. Переконайтеся, що **Docker** встановлений і запущений на вашій системі.
2. Запустіть контейнер командою в терміналі:
   ```bash
   sudo docker run --rm -p 3000:3000 bkimminich/juice-shop
   ```
   (Прапорець `--rm` автоматично видалить контейнер після зупинки, а `-p 3000:3000` прокидає порт 3000 на локальний хост).
3. Після того як у терміналі з'явиться повідомлення про старт сервера (`Server listening on port 3000`), відкрийте браузер і перейдіть за адресою:

`http://localhost:3000`

## Завдання 1: Пошук дошки результатів (Score Board)

**Мета:** знайти приховану сторінку зі списком усіх челенджів у додатку.

1. Відкриваємо DevTools (`F12`), переходимо у вкладку **Debugger** (або Sources) і в дереві скриптів відкриваємо `main.js`.
2. Через пошук усередині файлу (`Ctrl+F`) шукаємо `score-board` — у коді роутингу/компонентів видно `routerLink`, `'/score-board'`.
   <img width="1600" height="630" alt="image" src="https://github.com/user-attachments/assets/e762fb77-2386-4d13-88d9-69c7309cb1a6" />
3. Переходимо за знайденим маршрутом: `http://localhost:3000/#/score-board`.
4. Сторінка завантажується, челендж **Score Board** зараховується (`1/192` виконаних завдань).
   <img width="1600" height="630" alt="image" src="https://github.com/user-attachments/assets/8d9ee6b0-e90e-4abd-96dd-55b3ef74e956" />

## Завдання 2: Атака на пошуковий рядок (DOM XSS)

**Мета:** виконати конкретну DOM XSS-атаку за умовою челенджу (`Perform a DOM XSS attack with <iframe src="javascript:alert(`xss`)">.`).

<img width="361" height="167" alt="image" src="https://github.com/user-attachments/assets/5698b2fd-2e8f-468e-83df-9d146a195965" />

1. У верхньому полі пошуку (**Search**) вводимо пейлоад: `<iframe src="javascript:alert(`xss`)">` і натискаємо `Enter`.
2. Додаток рендерить `<iframe>` у DOM без санітизації, через що спрацьовує `alert`, а челендж **DOM XSS** зараховується.
3. На Score Board відображається банер успішного проходження та оновлений прогрес.
   <img width="1600" height="635" alt="image" src="https://github.com/user-attachments/assets/38134d86-6b62-49c4-b059-2b447a5e4957" />

### Додатково: Bonus Payload (XSS у пошуковому рядку)

**Мета:** перевірити вставку стороннього `<iframe>` (SoundCloud-плеєра) через той самий пошуковий рядок за умовою челенджу **Bonus Payload**.

<img width="360" height="171" alt="image" src="https://github.com/user-attachments/assets/cbfbf6f5-9701-4728-9204-22671b93b9a3" />

4. У верхньому полі пошуку (**Search**) вводимо пейлоад:
   ```html
   <iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="[https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true](https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true)"></iframe>
   ```
5. Натискаємо `Enter`. Плеєр рендериться у результатах пошуку та запускає відтворення, а челендж **Bonus Payload** зараховується.
   <img width="1600" height="582" alt="image" src="https://github.com/user-attachments/assets/402c7e3e-b43f-4826-902b-f42e5b591414" />

## Завдання 3: Витік конфіденційних даних (Sensitive Data Exposure) — пошук директорій через Gobuster

**Мета:** знайти приховані або публічно доступні директорії та файли на локальному інстансі OWASP Juice Shop.

1. Перший запуск `gobuster dir -u http://127.0.0.1:3000/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` зупинився з підказкою: сервер повертає `200` (довжина `9984`) на неіснуючі шляхи (wildcard-відповідь SPA), тому потрібно виключити довжину відповіді або статус-код.
   <img width="1600" height="369" alt="image" src="https://github.com/user-attachments/assets/6ec7fad0-4ad8-41f9-b5a4-1ced1276d999" />
2. Повторюємо сканування з прапорцем `--exclude-length 9984`:
   ```bash
   gobuster dir -u [http://127.0.0.1:3000/](http://127.0.0.1:3000/) -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt --exclude-length 9984
   ```
3. Серед знайдених шляхів з'являються `/media/` (`301`), `profile` (`500`), `video` (`200`), `/assets/` (`301`), `redirect` (`500`) та **`ftp`** (`200`, Size: `11319`) — цільова директорія для подальшої перевірки файлів.
   <img width="1600" height="375" alt="image" src="https://github.com/user-attachments/assets/b29a715c-4040-4539-8e93-848bc1a156eb" />
4. Переходимо в браузері за адресою `http://localhost:3000/ftp` — бачимо список файлів (зокрема `acquisitions.md`, `suspicious_errors.yml`, `package.json.bak`, `coupons_2013.md.bak`) і директорію `quarantine`.
   <img width="1600" height="352" alt="image" src="https://github.com/user-attachments/assets/6d395ad1-57da-41f5-b223-e67465f74dfb" />
5. Відкриваємо `http://localhost:3000/ftp/acquisitions.md` — файл доступний напряму, що зараховує челендж **Confidential Document**.
   <img width="1600" height="405" alt="image" src="https://github.com/user-attachments/assets/7baba56e-c480-4181-828c-6320a67e1244" />
   <img width="1600" height="264" alt="image" src="https://github.com/user-attachments/assets/24f40d5a-757d-4558-800a-1c1d770e08f5" />
6. При спробі відкрити `http://localhost:3000/ftp/suspicious_errors.yml` сервер повертає `403 Error: Only .md and .pdf files are allowed!` разом із stack trace.
   <img width="1600" height="460" alt="image" src="https://github.com/user-attachments/assets/7e6bb00a-595e-4aae-bd2f-adb676bb790c" />
7. Застосовуємо обхід фільтра через **Poison Null Byte** (`%2500.md` — подвійно закодований нульовий байт + дозволене розширення): переходимо за `http://localhost:3000/ftp/suspicious_errors.yml%2500.md`. Файл читається без помилки.
   <img width="1600" height="406" alt="image" src="https://github.com/user-attachments/assets/96e089d8-7f62-460d-b07d-adee43258162" />
8. Аналогічно перевіряємо бекап-файли (наприклад, `coupons_2013.md.bak` / `package.json.bak` з `%2500.md`). У результаті на Score Board одночасно зараховуються челенджі: **Error Handling**, **Misplaced Signature File**, **Poison Null Byte** та **Forgotten Sales Backup**.
   <img width="1600" height="504" alt="image" src="https://github.com/user-attachments/assets/64296679-e7e0-4b50-920d-6d08028b1ceb" />

## Завдання 4: Адмінська панель (SQL Injection)

**Мета:** увійти в акаунт адміністратора без знання пароля через вразливість SQL-ін'єкції у формі входу.

1. Переходимо на сторінку входу: `http://localhost:3000/#/login`.
2. У полі **Email** вводимо пейлоад: `' OR 1=1--`
3. У полі **Password** вводимо будь-яке значення та натискаємо **Log in**.
   <img width="1600" height="589" alt="image" src="https://github.com/user-attachments/assets/2b294018-cff0-4fac-bc7e-9450c83169da" />
4. Умова `1=1` завжди істинна, а `--` закоментовує перевірку пароля, тому система авторизує під першим користувачем у базі (адміністратором). Челендж **Login Admin** зараховується.
   <img width="1600" height="264" alt="image" src="https://github.com/user-attachments/assets/396270b2-508c-4720-897d-e4c75dd2f6cb" />

## Завдання 5 (додаткове, OWASP Top 10 — Injections): Вхід в акаунт користувача Jim (SQL Injection)

**Мета:** виконати додатковий челендж із категорії ін'єкцій — увійти в систему під акаунтом конкретного користувача (`jim@juice-sh.op`) без знання пароля.

1. Після попереднього входу під адміністратором (`admin@juice-sh.op`) припускаємо формат поштової адреси для користувача Jim — `jim@juice-sh.op`.
2. На сторінці входу (`http://localhost:3000/#/login`) у полі **Email** вводимо пейлоад: `jim@juice-sh.op'--`
3. У полі **Password** вводимо будь-яке значення та натискаємо **Log in**.
   <img width="1600" height="591" alt="image" src="https://github.com/user-attachments/assets/e6d0aab2-d250-43f8-b9e3-7313dd7df625" />
4. Одинарна лапка закриває строковий літерал email, а `--` закоментовує перевірку пароля — відбувається авторизація під акаунтом Jim, і челендж **Login Jim** зараховується.
   <img width="1600" height="266" alt="image" src="https://github.com/user-attachments/assets/7ad542df-5078-43a9-827a-f123e666022a" />
