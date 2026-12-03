# Registro dei progetti

Progetti dell'organizzazione e loro conformità alle linee guida. Aggiornare quando nasce un
progetto, quando cambia archetipo o quando il maintainer lo allinea a una nuova versione delle
linee guida. I registri tecnici restano nei contratti: sottodomini e alias nel frontend
(`INTEGRAZIONE.md` § 6), applicazioni SSO in Sestante (`INTEGRAZIONE-SSO.md` § 9).

| Piattaforma | Repo | Archetipo | Sottodominio | Linee guida | Deroghe e note |
|---|---|---|---|---|---|
| Frontend web (Caddy) | `agesci-campania-web-frontend` | C | — | da dichiarare | proprietario del contratto `INTEGRAZIONE.md`; manca la CI (§ 11) e il `CHANGELOG.md` |
| Sestante (SSO, Authentik) | `sestante` | C | `auth` | da dichiarare | proprietario del contratto `INTEGRAZIONE-SSO.md`; non usa release (aggiornamento con `git pull`, ammesso dal § 12); manca la CI (§ 11) |
| Plancia – Guidoncini Verdi | `plancia` | B | `plancia` | da dichiarare | CI solo per il manuale (manca la CI di § 11) e badge CI; usa Celery + Redis |
| Tana – Prenotazioni Base Aiello | `prenotazionebase` | A | `baseaiello` | da dichiarare | nome del repo diverso da quello della piattaforma; il `CLAUDE.md` indica commenti in inglese ma il codice è in italiano (§ 4) |
| Tema Django | `django-agesci-campania-theme` | E | — | da dichiarare | proprietario del contratto dell'interfaccia; pre-release 3.x ammessa; test senza pytest/ruff/mypy (deroga da registrare); Python 3.12 → 3.14 da fare |

«da dichiarare»: il progetto non ha ancora la riga `Linee guida: vX.Y` nel `CLAUDE.md` (azione
della versione 1.0, vedi `CHANGELOG.md`).
