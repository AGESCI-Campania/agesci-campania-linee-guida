# Registro dei progetti

Progetti dell'organizzazione e loro conformità alle linee guida. Aggiornare quando nasce un
progetto, quando cambia archetipo o quando il maintainer lo allinea a una nuova versione delle
linee guida. I registri tecnici restano nei contratti: sottodomini e alias nel frontend
(`INTEGRAZIONE.md` § 6), applicazioni SSO in Sestante (`INTEGRAZIONE-SSO.md` § 9).

| Piattaforma | Repo | Archetipo | Sottodominio | Linee guida | Deroghe e note |
|---|---|---|---|---|---|
| Frontend web (Caddy) | `agesci-campania-web-frontend` | C | — | v2.5 | proprietario del contratto `INTEGRAZIONE.md`; deroga § 3.2 (nessuna specifica separata: le decisioni sono nel `CLAUDE.md`); versioni con tag senza GitHub Release, aggiornamento con `git pull` (§ 12); dalla v1.1.0 il contratto rende obbligatori `_comune.sh` identico e `backup.sh` con timer |
| Sestante (SSO, Authentik) | `sestante` | C | `auth` | v2.5 | proprietario del contratto `INTEGRAZIONE-SSO.md`; non usa release (aggiornamento con `git pull`, ammesso dal § 12); deroga § 3.2 (nessun `CHANGELOG.md`); specifica nella root |
| Plancia – Guidoncini Verdi | `plancia` | B | `plancia` | v2.5 | deroghe § 6.1 (CSP più larga per Mailpit e Flower; `blob:` per immagini e anteprima PDF nella SPA), § 15 (manuale in `docs/manuale/`), § 2 (codici delle decisioni solo nel § 18 della specifica), § 9 e DOMINIO § 1 (un solo Capo Reparto referente per diario); `aggiorna.sh` passa al tag della release (ammesso dal contratto del frontend § 3); usa Celery + Redis; comunica i ruoli a Timone (`INTEGRAZIONE-RUOLI.md`) |
| Tana – Prenotazioni Base Aiello | `prenotazionebase` | A | `baseaiello` | v2.5 | nome del repo diverso da quello della piattaforma; `aggiorna.sh` passa al tag della release (ammesso dal contratto del frontend § 3); comunica i ruoli a Timone (`INTEGRAZIONE-RUOLI.md`) |
| Timone – Amministrazione regionale | `timone` | A | `segreteria` | v2.5 | in produzione dal 01/01/2027 (v1.0.0); sottodominio diverso dal nome della piattaforma; deroghe DOMINIO § 3 (anno scout dal 1° ottobre), DOMINIO § 1 e linee guida § 9 (negli incarichi in diarchia un posto maschile e uno femminile), § 8 (import dal browser con conferma), § 6.1 (CSP più larga solo nella pagina di Mailpit), § 9 (la segreteria può indicare sé stessa come capicampo: vale per un solo evento) |
| Tema Django | `django-agesci-campania-theme` | E | — | v2.5 | proprietario del contratto dell'interfaccia; pre-release 3.x ammessa; deroga § 3.2 (nessuna specifica separata: le decisioni sono nel `CLAUDE.md` e in `docs/`); non aderisce a `INTEGRAZIONE-RUOLI.md` (nessun utente né ruolo locale) |

«da dichiarare»: il progetto non ha ancora la riga `Linee guida: vX.Y` nel `CLAUDE.md` (azione
della versione 1.0, vedi `CHANGELOG.md`).
