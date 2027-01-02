# Changelog

Una sezione `## vX.Y — AAAA-MM-GG` per versione delle linee guida. Ogni sezione dice cosa è
cambiato e quali **azioni** devono fare i maintainer dei progetti per restare conformi.

## Non rilasciato

## v2.6 — 2027-01-02

### Cambiato

- § 9: durata dei ruoli globali Amministratore, Segreteria e Tecnico. Valgono solo in una sessione aperta
  con Sestante, per al massimo 4 ore dall'ultima lettura dei gruppi; dopo 30 giorni senza una nuova
  lettura sono sospesi anche per le email di gestione e per i ruoli comunicati a Timone. I controlli che
  proteggono l'account contano anche i ruoli sospesi o scaduti. Chi ha un ruolo solo da Sestante non si
  assegna da solo un ruolo locale; con l'impersonificazione conta la sessione di chi agisce davvero.
  Ruoli locali e superutenti di emergenza non cambiano.
- § 10: con un ruolo globale la conferma dell'identità, valida 5 minuti, serve sia per avviare sia per
  annullare un aggiornamento.
- `INTEGRAZIONE-RUOLI.md` § 5 e § 8: un ruolo globale si comunica solo se i gruppi sono stati letti negli
  ultimi 30 giorni. Il contratto non cambia versione.

### Azioni per i progetti

1. Sestante: aggiornare il contratto SSO (§ 1, § 6 e § 8) con la stessa durata.
2. Plancia, Tana e Timone: applicare la durata ai permessi, alle email di gestione e alla pagina
   Aggiornamenti, con i test di ogni limite (4 ore, 5 minuti, 30 giorni, accesso con altri metodi)
   e delle protezioni dell'account con un ruolo sospeso. Vietare a chi ha un ruolo solo da Sestante di
   assegnarsi un ruolo locale; dove c'è l'impersonificazione, contare la sessione di chi agisce davvero.
3. Plancia e Tana: applicare i 30 giorni anche ai ruoli comunicati a Timone.
4. Frontend e tema Django: nessuna, basta aggiornare la versione dichiarata.

## v2.5 — 2027-01-02

### Aggiunto

- § 9: ruolo globale tecnico, dal gruppo `tecnici` di Sestante. Apre solo la pagina Aggiornamenti e, in
  Timone, lo stato delle piattaforme.
- § 10: la pagina Aggiornamenti si apre anche al ruolo tecnico; alla conferma dell'identità si rileggono
  i gruppi.

### Cambiato

- `INTEGRAZIONE-RUOLI.md` § 5: «account di servizio» al posto di «account tecnici», per non confonderli
  con chi ha il ruolo tecnico. Il contratto non cambia versione.

### Azioni per i progetti

1. Sestante: creare il gruppo `tecnici` e aggiungerlo al contratto SSO. Viene prima dei punti 2 e 3.
2. Plancia e Tana: aprire la pagina Aggiornamenti al ruolo tecnico.
3. Timone: riconoscere il ruolo e aprirgli lo stato delle piattaforme e, quando c'è, la pagina
   Aggiornamenti.
4. Frontend e tema Django: nessuna, basta aggiornare la versione dichiarata.

## v2.4 — 2027-01-01

### Cambiato

- § 7: le piattaforme con archetipo B installano gli stili del tema dal pacchetto npm
  `@agesci-campania/theme` e non copiano più i partial SCSS. Riga del tema aggiornata nel § 0.2.
- § 5.1: l'eccezione che ammette la pre-release del tema 3.x vale anche per il pacchetto npm e per la
  versione di Bootstrap che richiede.

### Azioni per i progetti

1. Archetipo B (oggi solo Plancia): sostituire i partial copiati con il pacchetto npm.
2. Tutti gli altri: nessuna, basta aggiornare la versione dichiarata.

## v2.3 — 2027-01-01

### Aggiunto

- § 16, punto 11: la colonna della board dice a che punto è ogni issue («Backlog», «Ready»,
  «In progress», «In review»); la sposta l'agente che la sviluppa.

### Azioni per i progetti

1. Tutti: ricopiare nel `CLAUDE.md` la sezione «Issue» di `modelli/CLAUDE.md`.
2. Tutti: spostare nella colonna giusta le issue già aperte del proprio repo.

## v2.2 — 2027-01-01

### Cambiato

- § 16, punto 5: la issue la chiude l'agente del repo che ha fatto la modifica, dopo la conferma di chi
  l'ha chiesta; se cambia solo la documentazione, appena pubblicata.
- § 14 e `INTEGRAZIONE-RUOLI.md` § 1: il token per chiamare un'altra piattaforma può stare in `.env` oppure
  cifrato nel database di chi chiama, con la chiave fuori dal database e senza più mostrarlo.

### Azioni per i progetti

1. Tutti: ricopiare nel `CLAUDE.md` la sezione «Issue» di `modelli/CLAUDE.md`.
2. Timone: se il token degli inviti rispetta le condizioni del § 14, togliere la deroga.

## v2.1 — 2027-01-01

### Aggiunto

- § 16, punti 8-10: su richiesta gli agenti leggono le issue del proprio repo; una modifica a un altro
  progetto si chiede con una issue nel suo repo; le issue di chi non è dell'organizzazione aspettano la
  conferma dell'utente. Valgono anche per i progetti non ancora in produzione.

### Cambiato

- § 10 e § 13, `NUOVO-PROGETTO.md`, `INTEGRAZIONE-RUOLI.md` § 8: i contenuti per altri repo si chiedono
  con una issue, non si consegnano più all'utente.

### Azioni per i progetti

1. Tutti: ricopiare nel `CLAUDE.md` la sezione «Issue» di `modelli/CLAUDE.md` e correggere la riga «Non
   modificare altri repo dell'organizzazione» come nel modello.
2. Chi ha richieste in sospeso verso altri progetti: aprire le issue nei rispettivi repo.

## v2.0 — 2027-01-01

### Aggiunto

- § 16: le piattaforme in produzione e le librerie pubblicate tracciano gli sviluppi con una issue per
  ogni richiesta, raccolte nella board «Segnalazioni AGESCI Campania». Rimandi nei § 2, 12 e 13.
- `NUOVO-PROGETTO.md`: il repo si aggiunge alla board in fase F0.
- `modelli/CLAUDE.md`: sezione «Issue».

### Azioni per i progetti

1. Piattaforme in produzione e librerie pubblicate (oggi Plancia, Tana, Sestante, frontend, tema
   Django): da subito una issue per ogni nuova richiesta di modifica o correzione. Il lavoro già
   concluso non si registra a posteriori.
2. Gli stessi progetti: mettere nel `CLAUDE.md` la sezione «Issue» di `modelli/CLAUDE.md`, al posto
   dell'eventuale regola sulle issue già presente.
3. Progetti non ancora in produzione (oggi Timone): come al punto 2; l'obbligo scatta con la messa in
   produzione.

## v1.4 — 2027-01-01

### Cambiato

- `INTEGRAZIONE-RUOLI.md` § 3, § 5 e § 8: è `non_trovata` anche chi la piattaforma non può
  riconoscere come adulto.
- `INTEGRAZIONE-RUOLI.md` § 4 e § 8: le esclusioni del § 5 vengono prima di `ambigua`.

### Azioni per i progetti

1. Plancia e Tana: scrivere nella specifica da che cosa si riconosce un adulto, e aggiungere i due
   test.
2. Altri progetti: nessuna.

## v1.3 — 2027-01-01

### Aggiunto

- Contratto facoltativo `docs/INTEGRAZIONE-RUOLI.md`: le piattaforme comunicano i ruoli locali a
  Timone, in sola lettura (§ 0.2, § 9). Variabile `TIMONE_RUOLI_TOKEN` in `modelli/env.template`.
- § 14: se un servizio lo offrono più piattaforme, il contratto è unico e sta nelle linee guida.

### Corretto

- § 14: il `sub` di Sestante è uguale su tutte le piattaforme (`sub_mode: hashed_user_id`), non
  diverso per ognuna; l'email verificata resta per chi non è mai entrato con Sestante.

### Azioni per i progetti

1. Plancia e Tana: aderire al contratto `INTEGRAZIONE-RUOLI.md` seguendo la checklist del § 8.
2. Altri progetti: nessuna.

## v1.2 — 2026-12-31

Dall'esperienza di Plancia 3.1.0.

### Cambiato

- § 5.4: esempio di healthcheck per Celery beat (già richiesto dal § 10).
- § 6.1: CSP anche sulle pagine della SPA servite da nginx (archetipo B); `form-action` con l'host
  di Sestante e degli altri provider attivi; `"ninja"` in `INSTALLED_APPS` con django-ninja.
- § 8: con MFA obbligatoria, chi entra senza password deve poter attivare la prima MFA.

### Azioni per i progetti

1. Archetipi A e B: se la MFA è obbligatoria, provare la prima attivazione con un utente senza
   password (es. entrato da un invito).
2. Archetipi A e B: controllare che `form-action` ammetta `https://auth.agescicampania.net` e gli
   altri provider attivi, e provare il login con ciascuno.
3. Archetipo B: controllare che ogni `location` di nginx che serve file della SPA includa le
   intestazioni di sicurezza e, con django-ninja, che `"ninja"` sia in `INSTALLED_APPS`.
4. Archetipi C, D, E: nessuna.

## v1.1 — 2026-12-30

### Cambiato

- § 0.2 e § 10 allineati al contratto del frontend v1.1.0: `backup.sh` è uno dei tre script
  obbligatori e il suo timer si installa con `installa_timer_systemd` di `_comune.sh`.
- `modelli/env.template`: `BACKUP_DIR` e `BACKUP_GIORNI` commentate, come chiede il contratto (§ 3).

### Azioni per i progetti

1. Ricopiare `scripts/_comune.sh` dal frontend e installare il timer del backup con
   `installa_timer_systemd`, togliendo l'eventuale funzione propria da `scripts/_<progetto>.sh`.
2. In `.env.template` commentare `BACKUP_DIR` e `BACKUP_GIORNI`.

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
