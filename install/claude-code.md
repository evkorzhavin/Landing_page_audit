# Установка в Claude Code

Claude Code — единственный агент с **настоящей мультиагентностью**: 9 аналитиков работают параллельно как субагенты. Здесь система раскрывается полностью.

## Способ 1. Плагин-маркетплейс (рекомендую)

В сессии Claude Code:

```
/plugin marketplace add evkorzhavin/Landing_page_audit
/plugin install landing-audit@korzhavin
```

Перезапусти Claude Code. Готово — доступны команда `/audit-landing` и 9 субагентов `lp-*`.

## Способ 2. Клон в скиллы/агенты вручную

Глобально (для всех проектов):

```bash
git clone https://github.com/evkorzhavin/Landing_page_audit.git /tmp/lpa
cp -r /tmp/lpa/agents/*           ~/.claude/agents/
cp -r /tmp/lpa/commands/*         ~/.claude/commands/
cp -r /tmp/lpa/skills/landing-audit ~/.claude/skills/landing-audit
```

В конкретный проект — замени `~/.claude/` на `.claude/` в корне проекта.

## Как пользоваться

Полный аудит:

```
/audit-landing https://пример.рф
```

Один аналитик отдельно — попроси словами:

```
Разбери SEO этого лендинга через агента lp-seo: https://пример.рф
```

Или режим советчика:

```
/audit-landing https://пример.рф --советчик
```

## Проверка установки

- `/help` — команда `/audit-landing` видна в списке.
- `/agents` — видны субагенты `lp-seo`, `lp-ux`, … `lp-performance`.
