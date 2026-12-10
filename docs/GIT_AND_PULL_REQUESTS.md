# Git и Pull Requests

- `main` — стабильная ветка.
- `feature/<issue>-<name>` — новая функция.
- `bugfix/<issue>-<name>` — исправление.
- `docs/<issue>-<name>` — документация.
- Не работать прямо в `main`.
- Каждый PR ссылается на Issue.
- Merge — только после проверки и человеческого одобрения.

Пример:
```bash
git checkout main
git pull
git checkout -b feature/123-asset-catalog
# внести изменения только по Issue
git add <конкретные-файлы>
git commit -m "feat: implement asset catalog"
git push -u origin feature/123-asset-catalog
```

PR должен содержать описание изменений, ссылку на Issue, фактические команды/результаты проверок, риски и ограничения. Проверяющий сверяет критерии, архитектуру, безопасность, тесты и документацию.

Запрещено: прямой push в main, force push без разрешения, включение секретов и реальных медиафайлов.
