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
