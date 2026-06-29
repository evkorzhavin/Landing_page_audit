# Установка в Gemini CLI

⚠️ Кастомная команда Gemini CLI — **один промпт**, без параллельных субагентов. Ставим мастер-промпт.

## Глобальная команда (`~/.gemini/commands`)

```bash
mkdir -p ~/.gemini/commands
INSTR="$(curl -fsSL https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/audit-landing.md)"
cat > ~/.gemini/commands/audit-landing.toml <<EOF
description = "Полный аудит лендинга под рынок РФ — все направления по очереди"
prompt = """
$INSTR

---
Лендинг для аудита и контекст: {{args}}
"""
EOF
```

В Gemini CLI: `/commands reload`, затем `/audit-landing https://пример.рф`.

## Проект (`.gemini/commands`)

Замени `~/.gemini/commands` на `.gemini/commands` в корне проекта (перебивает глобальную при совпадении имени).

## Без инлайна (автообновляемый вариант)

Можно не вшивать текст, а заставить Gemini забирать промпт по ссылке:

```bash
cat > ~/.gemini/commands/audit-landing.toml <<'EOF'
description = "Аудит лендинга (тянет инструкцию из GitHub)"
prompt = "Прочитай https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/audit-landing.md и следуй ей. Лендинг: {{args}}"
EOF
```
