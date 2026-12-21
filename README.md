# Le russe, jour après jour

Сайт с уроками русского для франкоязычного ученика. Собирается GitHub Pages (Jekyll) автоматически, ничего устанавливать не нужно.

## Где что лежит

| Что | Файл |
|---|---|
| Главная страница (текст приветствия, карточки) | `index.html` |
| Уроки, по одному файлу на день | `_jours/jour-01.md`, `_jours/jour-02.md`, … |
| Шаблон нового дня | `MODELE-jour.md` |
| Промпт «слово дня» для Claude | `prompt-claude.md` |
| YouTube-каналы и советы | `ressources.md` |
| Название сайта | `_config.yml` → `title` |
| Цвета и шрифты | `assets/style.css` |

## Добавить новый день
1. Открой `MODELE-jour.md`, скопируй весь текст.
2. В папке `_jours` нажми **Add file → Create new file**, назови `jour-10.md` (следующий номер).
3. Вставь текст, поменяй `jour: 10`, заголовок, описание и содержание. **Commit changes**.
4. Через 1–2 минуты день появится на главной.

## Добавить видео
1. Загрузи ролик на YouTube с доступом **«По ссылке»** (Unlisted).
2. Из ссылки `https://youtu.be/AbC123xyz` или `https://www.youtube.com/watch?v=AbC123xyz` возьми ID: `AbC123xyz`.
3. В файле дня впиши `video: "AbC123xyz"`. **Commit changes**.

## Видео прямо на сайте (без YouTube)
Файл `.mp4` до 100 МБ кладётся в папку `videos/`, а в шапке дня пишется `video_fichier: "videos/jour-04.mp4"`. Если указано и `video_fichier`, и `video`, показывается файл.
