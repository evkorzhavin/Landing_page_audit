# Установка в Windsurf (Cascade)

⚠️ Workflow в Windsurf — последовательные шаги одного агента, без параллельных субагентов. И есть лимит 12 000 символов на файл (мастер-промпт укладывается).

## Workflow проекта

```bash
mkdir -p .windsurf/workflows
curl -fsSL https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/audit-landing.md \
  -o .windsurf/workflows/audit-landing.md
```

Вызов в Cascade: `/audit-landing`, затем укажи URL.

## Отдельные направления

```bash
for p in seo ux usability design copy psychology roi trust-legal performance; do
  curl -fsSL "https://raw.githubusercontent.com/evkorzhavin/Landing_page_audit/main/prompts/$p.md" \
    -o ".windsurf/workflows/lp-$p.md"
done
```
