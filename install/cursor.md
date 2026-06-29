# Установка в Cursor

⚠️ Cursor выполняет команду как **один промпт** — без параллельных субагентов. Ставим мастер-промпт (все направления по очереди).

## Команда проекта (`.cursor/commands`)

В корне проекта:

```bash
mkdir -p .cursor/commands
curl -fsSL https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/audit-landing.md \
  -o .cursor/commands/audit-landing.md
```

Вызов: набери `/` в чате Агента → выбери `audit-landing` → добавь URL.

## Глобально (все проекты)

Замени `.cursor/commands` на `~/.cursor/commands`.

## Отдельные направления

```bash
for p in seo ux usability design copy psychology roi trust-legal performance; do
  curl -fsSL "https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/$p.md" \
    -o ".cursor/commands/lp-$p.md"
done
```

> Команды появились в Cursor 1.6. Cursor постепенно переводит их на «Skills» — если `/команды` не работают в твоей версии, используй ручной режим (`install/manual.md`).
