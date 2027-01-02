# Ruoli locali comunicati a Timone — contratto

Contratto **facoltativo**: una piattaforma con ruoli locali PUÒ aderire; se aderisce, lo segue per
intero (§ 0.2 delle linee guida). Versione del contratto: **1**.

URL: <https://raw.githubusercontent.com/AGESCI-Campania/agesci-campania-linee-guida/main/docs/INTEGRAZIONE-RUOLI.md>

## 1. Scopo e chi fa cosa

In Timone, chi gestisce gli account di Sestante vede in quali piattaforme entra una persona e con
quali ruoli. I ruoli globali stanno in Sestante; quelli locali solo nelle piattaforme, che restano
le uniche a gestirli.

| Chi | Cosa fa |
|---|---|
| Piattaforma | offre l'endpoint in sola lettura e genera il token |
| Timone | unico client, solo dal server; configura per ogni piattaforma codice, nome, indirizzo https e token |

Timone:

- non salva copie dei ruoli;
- mostra la pagina solo a chi gestisce gli account di Sestante;
- tiene il token in `.env` o cifrato nel proprio database (§ 14 delle linee guida);
- se la piattaforma non risponde, è in manutenzione o dà errore, mostra «non disponibile», mai
  «nessun ruolo»;
- con `non_trovata` scrive «nessun ruolo comunicato», non «non ha accesso».

## 2. Richiesta

```
POST /api/integrazioni/v1/ruoli
Authorization: Bearer <token>
Content-Type: application/json

{"persone": [{"uid": "…", "email": "nome@example.org"}]}
```

- POST perché le email non finiscano nei log; l'endpoint non modifica nulla.
- Da 1 a 100 persone; `uid` ed `email` obbligatori, `uid` non ripetuti.
- Indirizzo senza barra finale e senza redirect; niente cookie né CSRF: vale solo il token.

## 3. Risposta

```json
{
  "versione": 1,
  "piattaforma": "tana",
  "generato_il": "2027-01-10T09:30:00+01:00",
  "persone": [{
    "uid": "…",
    "esito": "trovata",
    "riconosciuta_per": "uid",
    "attiva": true,
    "ruoli": [{
      "codice": "RESPONSABILE", "etichetta": "Responsabile della base",
      "origine": "locale", "ambito": null, "dal": null, "al": null
    }]
  }]
}
```

| Campo | Regola |
|---|---|
| `piattaforma` | slug della piattaforma su Sestante |
| `persone` | una voce per persona chiesta, nello stesso ordine, con l'`uid` ricevuto |
| `esito` | `trovata`, `non_trovata`, `ambigua` |
| `riconosciuta_per` | `uid` o `email`; `null` se non `trovata` |
| `attiva` | `false` se l'account locale è disattivato, con `ruoli` vuoto; `null` se non `trovata` |
| `ruoli` | vuoto anche per chi ha un account ma nessun ruolo valido, salvo le esclusioni del § 5, e se non `trovata` |
| `origine` | `locale`, oppure `sestante` per un ruolo globale ricevuto dal login |
| `ambito` | testo leggibile (gruppo, zona, edizione) o `null`; mai nomi di persone |
| `dal`, `al` | `AAAA-MM-GG`, `al` compreso; `null` se la piattaforma non ha la data. Mai inventate |

## 4. Riconoscimento

1. Per `uid`: è il `sub` di Sestante salvato al login (con allauth `SocialAccount.uid`, **solo** con
   `provider="sestante"`). Richiede `sub_mode: hashed_user_id`.
2. Altrimenti per email, senza distinguere le maiuscole, per chi non è mai entrato con Sestante.
3. Se l'account trovato per email ha un altro `uid` di Sestante, o ce n'è più d'uno: `ambigua`.

Le esclusioni del § 5 vengono prima di `ambigua`: se l'account trovato, o uno di quelli trovati per
email, è escluso, l'esito è `non_trovata` e la ricerca si ferma.

## 5. Regole non negoziabili

- Solo ruoli validi in quel momento: niente revocati o scaduti. Si usa la stessa funzione con cui la
  piattaforma decide i permessi.
- Un ruolo globale (`origine: sestante`) si comunica solo se i gruppi sono stati letti da Sestante negli
  ultimi 30 giorni (§ 9 delle linee guida). Il limite di 4 ore riguarda le sessioni e qui non conta.
- Mai ruoli o dati di minorenni: è `non_trovata` chi ha solo ruoli da ragazzo, anche revocati, scaduti
  o con l'account disattivato, e chi è registrato come ragazzo.
- Nel dubbio si esclude: è `non_trovata` anche chi la piattaforma non può riconoscere come adulto
  dai propri dati (per esempio un account senza anagrafica e senza ruoli da adulto, neanche
  passati). Ogni piattaforma scrive nella propria specifica da che cosa riconosce un adulto.
- Mai superutenti e account di servizio: `non_trovata`.
- Niente codice socio, telefono, data di nascita né elenco completo delle persone.

## 6. Sicurezza

- Token casuale di almeno 32 caratteri in `.env` (`TIMONE_RUOLI_TOKEN`), diverso per ogni
  piattaforma, confrontato a tempo costante, sostituibile; vale solo per questo indirizzo.
- Senza token configurato l'endpoint risponde 404 e l'app si avvia comunque.
- Solo sull'URL pubblico, in https.
- Limite di richieste scelto dalla piattaforma, non sotto 30 al minuto.
- Nei log quante persone, mai chi.
- Risposta entro 3 secondi per 100 persone: numero di query costante, non una per persona.

| Errore | Quando |
|---|---|
| 401 | token assente o errato |
| 404 | token non configurato sulla piattaforma |
| 422 | richiesta errata, compreso più di 100 persone |
| 429 | troppe richieste |
| 503 | manutenzione |

Mai dati personali nel testo dell'errore.

## 7. Versioni

Campi nuovi facoltativi non cambiano versione, e Timone ignora quelli che non conosce. Togliere un
campo o cambiarne il significato richiede la v2, con un indirizzo nuovo.

## 8. Checklist per aderire

- [ ] decisione nella specifica
- [ ] endpoint, `TIMONE_RUOLI_TOKEN` in `.env.template`, `docs/installazione.md`
- [ ] informativa aggiornata
- [ ] test: uid, email, ambigua, non trovata, disattivato, revocato, scaduto, ruolo globale
      non riletto da oltre 30 giorni, minorenni (anche
      revocati), account di cui non si sa se sia di un adulto, account escluso con un altro `uid`,
      superutente, `uid` di un altro provider, token assente ed errato, oltre 100, numero di query
- [ ] riga nel registro (§ 9), chiesta con una issue nel repo delle linee guida (§ 16)

## 9. Registro

| Piattaforma | Codice | Indirizzo | Stato |
|---|---|---|---|
| Tana | `tana` | `https://baseaiello.agescicampania.net/api/integrazioni/v1/ruoli` | attivo |
| Plancia | `plancia` | `https://plancia.agescicampania.net/api/integrazioni/v1/ruoli` | attivo |
