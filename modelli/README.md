# Modelli

File da copiare in un progetto nuovo e completare nei segnaposto `<…>`. Le versioni indicate
sono quelle verificate nei progetti di riferimento alla data dell'ultima modifica di questa
cartella: riverificarle al momento della copia.

| File | Destinazione nel progetto | Origine |
|---|---|---|
| `CLAUDE.md` | `CLAUDE.md` | struttura di Tana, regole delle linee guida |
| `gitignore` | `.gitignore` | Tana |
| `env.template` | `.env.template` | variabili comuni di Plancia e Tana |
| `mise.toml` | `mise.toml` | Tana |
| `ci.yml` | `.github/workflows/ci.yml` | Tana (+ controllo di `_comune.sh`) |
| `pre-commit-config.yaml` | `.pre-commit-config.yaml` | Tana |
| `CHANGELOG.md` | `CHANGELOG.md` | Tana |
| `LICENSE` | `LICENSE` | MIT, da aggiornare con l'anno |

## Badge del README

Ordine: CI, licenza, Python, framework con versione, PostgreSQL, uv, Ruff, stato (facoltativo).

```markdown
[![CI](https://github.com/AGESCI-Campania/<nome-repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/AGESCI-Campania/<nome-repo>/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.14%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.1-092E20.svg?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1.svg?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![uv](https://img.shields.io/badge/packaged%20with-uv-DE5FE9.svg?logo=uv&logoColor=white)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Linee guida](https://img.shields.io/badge/linee%20guida-v1.0-6F2C91.svg)](https://github.com/AGESCI-Campania/agesci-campania-linee-guida)
[![Stato](https://img.shields.io/badge/stato-F0%20impianto-orange.svg)](docs/<Nome>_Progettazione.md)
```
