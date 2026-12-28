# Rulesety repozitářů

Soubory v této složce jsou přesný obsah rulesetů nastavených v repozitářích organizace
`janribka-apps` (stav k 2026-12-29). Slouží jako záloha a podklad pro změny: ruleset uprav tady
v PR a po merge ho nahraj příkazem níže, aby soubor a nastavení v GitHubu zůstaly stejné.

Rulesety jdou na plánu Free jen ve veřejných repech (consumption-api, consumption-web,
.github). Soukromá repa (consumption-gitops, claude-config) chránit nejde; mají jen nastavení
merge (jen squash, mazání větve po merge).

## Co který ruleset dělá

| Soubor | Pravidla | Repo (ID rulesetu) |
| --- | --- | --- |
| `api-main.json` | **Main branch protection** pro consumption-api: viz společná pravidla níže, povinné kontroly `Test + Lint + Static Analysis`, `Docker Build Test`, `pr / PR title + labels`, `actionlint`. | consumption-api (30746934) |
| `web-main.json` | **Main branch protection** pro consumption-web: povinné kontroly `Lint + Typy + Testy + Build`, `E2E (Playwright)`, `Docker Build Test`, `pr / PR title + labels`, `actionlint`. | consumption-web (15891591) |
| `dotgithub-main.json` | **Main branch protection** pro .github: povinné kontroly `actionlint`, `yamllint`, `pr / PR title + labels` (sdílená kontrola volaná z vlastního `pr-checks.yml`). | .github (30747243) |

Společná pravidla všech „Main branch protection“ (výchozí větev `main`):

- `main` nejde smazat ani do ní udělat force push,
- změna jen přes PR: 0 schválení, merge jen squashem,
- povinné kontroly musí projít; kontroly musí pocházet z GitHub Actions (`integration_id` 15368),
- větev PR nemusí být aktuální vůči `main` (`strict_required_status_checks_policy: false`),
- kontroly se nevynucují při vytvoření větve (`do_not_enforce_on_create: true`),
- bez výjimek (`bypass_actors` je prázdné), platí i pro administrátora.

Název povinné kontroly je název jobu, u volaného workflow `<job volajícího> / <job workflow>`
(např. `pr / PR title + labels`).

## Větve PR

Ostatní větve chráněné nejsou, takže větve PR jde aktualizovat rebasem a pushnout s
`--force-with-lease` (ruleset „All branches protection“ byl kvůli tomu 2026-12-29 smazán).
Větev PR proto může být na GitHubu přepsaná: před pokračováním v práci na existující větvi
vždy nejdřív `git fetch origin` a `git status -sb`. Pokud se lokální větev rozešla s
`origin/<větev>`, nemerguj je; přenes svoje lokální commity na `origin/<větev>` (rebase).

## Příkazy

Z kořene tohoto repa v Git Bash, `gh` přihlášené jako administrátor repa:

```bash
R=janribka-apps

# Seznam rulesetů repa a jejich ID
gh api repos/$R/consumption-api/rulesets -q '.[] | "\(.id) \(.name) \(.enforcement)"'

# Nový ruleset (vrátí ID)
gh api -X POST repos/$R/consumption-api/rulesets --input rulesets/api-main.json -q .id

# Změna existujícího rulesetu: celý ruleset se nahradí obsahem souboru
gh api -X PUT repos/$R/consumption-api/rulesets/30746934 --input rulesets/api-main.json -q .id
gh api -X PUT repos/$R/consumption-web/rulesets/15891591 --input rulesets/web-main.json -q .id
gh api -X PUT repos/$R/.github/rulesets/30747243 --input rulesets/dotgithub-main.json -q .id

# Kontrola: pravidla, která na main opravdu platí
gh api repos/$R/consumption-api/rules/branches/main -q '[.[].type] | join(",")'
# deletion,non_fast_forward,pull_request,required_status_checks

# Povinné kontroly v rulesetu
gh api repos/$R/consumption-api/rulesets/30746934 \
  -q '[.rules[] | select(.type=="required_status_checks") | .parameters.required_status_checks[].context] | join(", ")'

# Rollback: ruleset okamžitě vypnout (pravidla zůstanou uložená)
gh api -X PUT repos/$R/<repo>/rulesets/<id> -f enforcement=disabled
```

Novou povinnou kontrolu přidej do rulesetu až potom, co workflow s ní je v `main` a jednou
proběhla; jinak čeká každý PR na kontrolu, která nikdy nepřijde.
