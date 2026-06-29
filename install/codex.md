# Установка в OpenAI Codex CLI

⚠️ Codex запускает **один агент** за сессию — без параллельных субагентов. Ставим мастер-промпт: один агент проходит все 9 направлений по очереди. Результат тот же, просто не параллельно.

## Способ 1. Custom prompt

```bash
mkdir -p ~/.codex/prompts
curl -fsSL https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/audit-landing.md \
  -o ~/.codex/prompts/audit-landing.md
```

Перезапусти Codex. Вызов из меню команд: `/prompts:audit-landing`, затем укажи URL.

Отдельные направления — по желанию:

```bash
for p in seo ux usability design copy psychology roi trust-legal performance; do
  curl -fsSL "https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/$p.md" \
    -o "~/.codex/prompts/lp-$p.md"
done
```

## Способ 2. Agent Skills (если в твоей версии Codex есть Skills)

В свежих версиях Codex кастомные промпты помечены как устаревающие в пользу Skills. Если у тебя есть `~/.codex/skills/`:

```bash
git clone https://github.com/evkorzhavin/Landing_page_audit.git /tmp/lpa
mkdir -p ~/.codex/skills/landing-audit
cp /tmp/lpa/prompts/audit-landing.md ~/.codex/skills/landing-audit/SKILL.md
```

> ⚠️ На некоторых сборках Codex (≈0.117.0) промпты из `~/.codex/prompts` переставали показываться в меню. Если команда не появилась — обнови Codex или используй Skills/ручной режим (`install/manual.md`).
