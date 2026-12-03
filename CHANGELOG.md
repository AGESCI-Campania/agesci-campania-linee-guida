# Changelog

Una sezione `## vX.Y — AAAA-MM-GG` per versione delle linee guida. Ogni sezione dice cosa è
cambiato e quali **azioni** devono fare i maintainer dei progetti per restare conformi.

## Non rilasciato

## v1.0 — 2026-12-03

Prima versione, ricavata dalle convenzioni già in uso in `agesci-campania-web-frontend`,
`sestante`, `plancia`, `prenotazionebase` (Tana) e `django-agesci-campania-theme`.

### Contenuto

- Linee guida (`docs/LINEE-GUIDA.md`): gerarchia dei documenti e deroghe, processo con
  specifica e decisioni numerate, struttura dei repo, lingua, stack e archetipi, convenzioni
  Django, interfaccia, dati personali, SSO, deploy, CI, release, regole per gli agenti,
  integrazione tra piattaforme.
- Dominio associativo (`docs/DOMINIO.md`), checklist del progetto nuovo, registro dei progetti.
- Modelli di file e skill per gli agenti.

### Azioni per i progetti

1. Aggiungere al `CLAUDE.md` la sezione «Linee guida comuni» di `modelli/CLAUDE.md`, con
   `Linee guida: v1.0` e le eventuali deroghe.
2. Verificare i punti già noti come scostamenti nel registro (`docs/REGISTRO.md`): sistemarli o
   registrarli come deroga.
3. Aggiornare la propria riga di `docs/REGISTRO.md`.
