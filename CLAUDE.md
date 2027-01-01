# CLAUDE.md — agesci-campania-linee-guida

Guida per Claude Code quando lavora **in questo repo**. Per le regole che valgono nei progetti
vedi `docs/LINEE-GUIDA.md` (è il prodotto di questo repo, non le istruzioni per lavorarci).

## Cos'è

Linee guida comuni ai progetti dell'organizzazione `AGESCI-Campania`: solo documentazione,
modelli di file e una skill. Nessuna applicazione. Gli agenti degli altri repo le leggono
dall'URL raw di `main`: **ciò che si pubblica su `main` vale subito per tutti**.

## Regole di manutenzione

- **Versione**: ogni modifica normativa (una regola cambia, si aggiunge o si toglie) aumenta la
  versione in tre punti nello stesso commit: intestazione di `docs/LINEE-GUIDA.md`, badge del
  `README.md`, nuova sezione di `CHANGELOG.md`. MINOR se i progetti esistenti restano conformi
  o possono adeguarsi con calma, MAJOR se devono cambiare. Correzioni di forma (refusi, link)
  non cambiano versione.
- Ogni sezione del `CHANGELOG.md` ha «Azioni per i progetti»: cosa deve fare il maintainer di
  ogni progetto, verificabile (file, impostazione, controllo di CI). «Nessuna» se non serve niente.
- **Niente doppioni dei contratti**: `INTEGRAZIONE.md` (frontend), `INTEGRAZIONE-SSO.md`
  (Sestante) e `llms.txt` del tema sono la fonte; qui solo un riassunto di una riga e il
  rimando. Se un contratto cambia e una riga qui diventa falsa, si corregge la riga.
  Eccezione: il contratto `docs/INTEGRAZIONE-RUOLI.md` (ruoli locali comunicati a Timone) ha la
  fonte qui, perché il servizio lo offrono più piattaforme; qui sta anche il suo registro (§ 9).
- I numeri di paragrafo (`§ n.m`) di `LINEE-GUIDA.md` sono citati dai `CLAUDE.md` dei progetti
  nelle deroghe: non rinumerare; una sezione nuova va in fondo, una sezione eliminata resta con
  «(abrogato in vX.Y)».
- `modelli/` e `skills/` devono restare coerenti con `LINEE-GUIDA.md` nello stesso commit.
- Versioni di librerie, azioni GitHub e immagini nei modelli: solo quelle verificate (in un
  progetto reale o sul registry), indicando dove; mai a memoria.
- `docs/REGISTRO.md` si aggiorna quando un progetto nasce o dichiara una nuova conformità.

## Convenzioni

- Licenza MIT, copyright Andrea Bruno. Testi in italiano. Commit `docs:`/`feat:`/`fix:` in italiano.
- Non modificare altri repo dell'organizzazione da qui: preparare il testo e chiedere la modifica con
  una issue nel repo interessato (§ 16 delle linee guida).
- Una regola nuova si scrive solo se approvata dall'utente: proporla, non introdurla.
- Issue come nel § 16 di `docs/LINEE-GUIDA.md`, ma solo per le modifiche alle regole, ai modelli e
  alla skill: gli aggiornamenti di `docs/REGISTRO.md` e del registro dei ruoli non ne hanno bisogno
  (se li chiede un altro progetto con una issue, si usa quella).

## Rilascio

Tag `vX.Y` e GitHub Release con la sezione del `CHANGELOG.md`, così i progetti possono citare
una versione precisa (`.../agesci-campania-linee-guida/vX.Y/docs/LINEE-GUIDA.md`).

Dopo ogni release aprire in automatico, senza chiedere conferma, una issue in ogni repo di
`docs/REGISTRO.md` (etichetta `richiesta`, § 16 punto 9): versione uscita, cosa cambia, le «Azioni per i progetti» che lo riguardano e il link alla
release. Se per quel progetto non c'è nessuna azione, la issue chiede solo di aggiornare la versione
dichiarata. Se nel repo c'è già una issue aperta sullo stesso lavoro, non aprirne un'altra: aggiungere
lì un commento. Si chiude quando il progetto dichiara la versione nuova e la riga del registro è aggiornata.
