# team-tools

Навчальний приклад каталогу плагінів (marketplace) для команди. Щоб зробити власний каталог, скопіюйте ці файли у свій git-репозиторій.

## Як встановити плагін

```
/plugin marketplace add burnjohn/marketplace-demo-tools
/plugin install spec-tools@team-tools
```

`burnjohn/marketplace-demo-tools` є адресою цього демо-репозиторію на GitHub. Для власного каталогу замініть її на адресу свого репозиторію. `team-tools` є назвою каталогу з файлу `.claude-plugin/marketplace.json`.

## Як додати плагін

1. Створіть папку `plugins/<назва>/` з файлом `.claude-plugin/plugin.json`.
2. Додайте skills у `plugins/<назва>/skills/<назва-skill>/SKILL.md`.
3. Додайте запис у `.claude-plugin/marketplace.json`. Назва має збігатися з `plugin.json`.
4. Перевірте: `claude plugin validate ./plugins/<назва>`.
5. Відкрийте PR. Після змін піднімайте версію.

## Чого тут не має бути

Ключів і паролів, абсолютних шляхів, правил 1 конкретного репозиторію.

Документація: https://code.claude.com/docs/en/plugin-marketplaces
