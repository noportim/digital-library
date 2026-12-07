# Загрузка материалов на GitHub

Откройте терминал в корне распакованной папки `digital-library`. Для первой загрузки в пустой репозиторий выполните:

```bash
git init
git branch -M main
git add .
git commit -m "docs: add digital library project materials"
git remote add origin https://github.com/noportim/digital-library.git
git push -u origin main
```

## Назначение команд

| Команда | Действие |
| --- | --- |
| `git init` | Создаёт локальный репозиторий |
| `git branch -M main` | Называет основную ветку main |
| `git add .` | Добавляет файлы к следующему коммиту |
| `git commit -m ...` | Сохраняет набор изменений |
| `git remote add origin ...` | Указывает адрес репозитория GitHub |
| `git push -u origin main` | Отправляет коммиты и связывает ветку с GitHub |

## Следующие изменения

```bash
git add .
git commit -m "docs: update individual work"
git push
```

Если репозиторий GitHub уже содержит файлы и коммиты, сначала клонируйте его, скопируйте материалы в полученную папку и используйте `git add`, `git commit` и `git push`. Не применяйте принудительную отправку для обхода конфликта истории.

