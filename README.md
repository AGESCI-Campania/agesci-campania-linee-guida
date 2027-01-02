# Linee guida delle piattaforme AGESCI Campania

[![Linee guida](https://img.shields.io/badge/linee%20guida-v2.6-6F2C91.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Lingua](https://img.shields.io/badge/lingua-italiano-009246.svg)](docs/LINEE-GUIDA.md)
[![Per agenti](https://img.shields.io/badge/Claude%20Code-ready-D97757.svg)](skills/agesci-campania-piattaforme/SKILL.md)

Base comune di regole per chi sviluppa le piattaforme dell'organizzazione
[`AGESCI-Campania`](https://github.com/AGESCI-Campania) — persone e agenti AI. Si aggiorna nel
tempo; ogni progetto dichiara a quale versione è conforme e il suo maintainer lo allinea quando
la versione cambia.

## Cosa c'è

| Documento | Per cosa |
|---|---|
| [`docs/LINEE-GUIDA.md`](docs/LINEE-GUIDA.md) | **le regole**: processo, repo, lingua, stack, Django, interfaccia, dati, SSO, deploy, CI, release, agenti, integrazioni, issue |
| [`docs/DOMINIO.md`](docs/DOMINIO.md) | struttura dell'associazione, diarchia, ruoli, censimento, trappole degli export |
| [`docs/NUOVO-PROGETTO.md`](docs/NUOVO-PROGETTO.md) | checklist per avviare un progetto, dall'analisi alla produzione |
| [`docs/INTEGRAZIONE-RUOLI.md`](docs/INTEGRAZIONE-RUOLI.md) | contratto facoltativo: ruoli locali comunicati a Timone |
| [`docs/REGISTRO.md`](docs/REGISTRO.md) | progetti esistenti, archetipo, conformità |
| [`modelli/`](modelli/) | file da copiare in un progetto nuovo (`CLAUDE.md`, `.gitignore`, CI, mise, …) |
| [`skills/agesci-campania-piattaforme/`](skills/agesci-campania-piattaforme/SKILL.md) | skill per Claude Code e agenti compatibili |
| [`CHANGELOG.md`](CHANGELOG.md) | versioni e **azioni richieste ai progetti** |

Le regole di servizio non stanno qui ma nei repo che offrono il servizio, e qui sono solo
richiamate: reverse proxy e deploy in
[`agesci-campania-web-frontend`](https://github.com/AGESCI-Campania/agesci-campania-web-frontend/blob/main/docs/INTEGRAZIONE.md),
SSO in [`sestante`](https://github.com/AGESCI-Campania/sestante/blob/main/docs/INTEGRAZIONE-SSO.md),
interfaccia nel [tema Django](https://django-agesci-campania-theme.readthedocs.io/it/latest/llms.txt).
Fa eccezione il contratto sui ruoli locali, offerto da più piattaforme e quindi tenuto qui.

## Come si usa

**In un progetto nuovo**: seguire [`docs/NUOVO-PROGETTO.md`](docs/NUOVO-PROGETTO.md) e partire da
[`modelli/CLAUDE.md`](modelli/CLAUDE.md), che contiene già il rimando a queste linee guida.

**In un progetto esistente**: aggiungere al `CLAUDE.md` la sezione «Linee guida comuni» del
modello, con la versione a cui il progetto è conforme e le eventuali deroghe.

**Per gli agenti**: il `CLAUDE.md` di ogni progetto rimanda all'URL raw, sempre aggiornato:

```
https://raw.githubusercontent.com/AGESCI-Campania/agesci-campania-linee-guida/main/docs/LINEE-GUIDA.md
```

Oppure si installa la skill nel progetto:

```bash
npx skills add AGESCI-Campania/agesci-campania-linee-guida
```

## Come cambia

Proposte con una issue o una pull request. Ogni modifica normativa porta una nuova versione
(`MAJOR.MINOR`) e una sezione in [`CHANGELOG.md`](CHANGELOG.md) con le azioni per i progetti; i
maintainer dei progetti le applicano e aggiornano la versione dichiarata nel proprio `CLAUDE.md`
e nel [registro](docs/REGISTRO.md).

## Licenza

[MIT](LICENSE) © Andrea Bruno
