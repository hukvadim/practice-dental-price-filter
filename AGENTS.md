# AGENTS.md — Сторінка цін стоматології з записом

Завдання DevGuide: https://devguide.com.ua/practice/dental-price-filter · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `categories`: Чотири розділи та «Усі», фільтрація без перезавантаження.
- `data`: 10 послуг і ціни відповідають єдиному навчальному джерелу.
- `format`: Ціни у гривнях, включно з нульовою ціною, читаються правильно.
- `booking`: Кнопка запису показує навчальне повідомлення, не надсилає реальну заявку.
- `mobile`: 375px без горизонтального прокручування; кнопки доступні клавіатурою.
- `update`: Новий рядок додається в один файл, є коротка інструкція.

Паспорт: `task.slug` = `dental-price-filter`, `task.version` = `1.0.0`.
