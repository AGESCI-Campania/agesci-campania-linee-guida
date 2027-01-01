# Avviare un nuovo progetto

Sequenza operativa. Le regole sono in [`LINEE-GUIDA.md`](LINEE-GUIDA.md); qui c'è l'ordine dei passi.

## 1. Analisi (nessun codice)

- [ ] Scopo, utenti, ruoli (globali da Sestante, locali della piattaforma), livello associativo
      (gruppo, zona, regione) — vedi [`DOMINIO.md`](DOMINIO.md).
- [ ] La piattaforma ha ruoli locali da comunicare a Timone? (§ 9)
- [ ] Dati trattati, in particolare dati di minorenni; tempi di conservazione.
- [ ] Archetipo (§ 5.3) e componenti facoltativi (Celery, Wagtail, Firebase…), con motivazione.
- [ ] Integrazioni: SSO Sestante (quasi sempre), altre piattaforme (§ 14), sistemi esterni.
- [ ] Se sostituisce qualcosa: audit del codice e dei dati reali esistenti.
- [ ] Sottodominio `<nome>.agescicampania.net` e nome del repo.

## 2. Specifica

- [ ] `docs/<Nome>_Progettazione.md` con decisioni `D-xx`/`A-xx`, proposte `P-xx`, verifiche aperte `V-xx`.
- [ ] Deroghe alle linee guida, se ce ne sono, decise qui (§ 0.3).
- [ ] Approvazione di chi ha in carico il progetto.

## 3. Impianto (fase F0)

- [ ] Repo in `AGESCI-Campania`, copiare da [`modelli/`](../modelli/): `LICENSE`, `CLAUDE.md`,
      `gitignore` → `.gitignore`, `CHANGELOG.md`, `env.template` → `.env.template`,
      `mise.toml`, `ci.yml` → `.github/workflows/ci.yml`, `pre-commit-config.yaml` →
      `.pre-commit-config.yaml`; compilare i segnaposto `<…>`.
- [ ] Repo aggiunto alla board delle segnalazioni: riga in `REPO_BOARD` e script consegnati all'utente
      (§ 16).
- [ ] `README.md` con i badge ([`modelli/README.md`](../modelli/README.md)).
- [ ] Stack con versioni verificate al momento (uv, registry, release ufficiali), `uv.lock` committato.
- [ ] Impianto Django (§ 6.1): settings, `accounts.User`, `/healthz/`, manutenzione, pagine d'errore, CSP.
- [ ] Compose di produzione e di sviluppo, `Dockerfile`, `deploy/` (entrypoint, nginx interno)
      secondo il contratto del frontend — riferimento operativo: Tana o Plancia.
- [ ] `scripts/_comune.sh` copiato **identico** dal frontend; `installa.sh`, `aggiorna.sh`,
      `backup.sh`, `_<progetto>.sh`.
- [ ] CI verde; `docs/installazione.md` iniziale.
- [ ] `CLAUDE.md`: versione delle linee guida, tabella delle fasi.

## 4. Sviluppo (F1…)

- [ ] Una fase alla volta, tabella delle fasi e `CHANGELOG.md` aggiornati alla fine di ognuna.
- [ ] SSO secondo il contratto di Sestante; blueprint `provider-<slug>.yaml` **preparato** (non
      applicato) con la callback verificata sulla libreria installata.
- [ ] Manuale d'uso per ruolo, se ci sono utenti finali.

## 5. Messa in produzione (ultima fase)

- [ ] Prova completa su una macchina di prova: installazione, aggiornamento, backup e ripristino.
- [ ] Release `v1.0.0` (§ 12).
- [ ] Chiedere con una issue nei rispettivi repo (§ 16): blocco
      `caddy/sites/<progetto>.caddy` + riga del registro per il frontend; blueprint + riga del
      registro per Sestante.
- [ ] DNS, `installa.sh` sul server, blocco Caddy, blueprint, client id/secret nel `.env`.
- [ ] Verifica end-to-end (contratto SSO § 7 punto 4).
- [ ] Riga in [`REGISTRO.md`](REGISTRO.md) di queste linee guida.
- [ ] Da qui in poi una issue per ogni richiesta di modifica o correzione (§ 16).
