# Dominio: l'associazione per chi scrive software

Cosa serve sapere di AGESCI per modellare dati, ruoli e accessi. Le regole operative stanno in
[`LINEE-GUIDA.md`](LINEE-GUIDA.md); qui c'è il contesto. In caso di dubbio su un caso concreto
si chiede a chi ha in carico il progetto: lo Statuto e i regolamenti AGESCI prevalgono su questa sintesi.

## 1. Diarchia

Ogni ruolo associativo rivolto agli adulti (capi), salvo diversa indicazione, è in **diarchia**:
due persone, possibilmente un uomo e una donna. Uno dei due posti può essere **vacante**.
Conseguenze sul modello dati: un ruolo ha fino a due titolari, nessun vincolo «esattamente due»,
nessun vincolo rigido sul genere (è una preferenza, non una regola applicabile dal software).

## 2. Livelli

```
Nazionale ─ Regione (Campania) ─ Zona (11) ─ Gruppo ─ Unità ─ (Squadriglia, solo Reparto)
```

### 2.1 Gruppo

- Gestito dalla **Comunità Capi** (Co.Ca.): i capi sono pari; i **Capigruppo** (diarchia) coordinano.
  L'**Assistente Ecclesiastico** di Gruppo è di pari livello ai Capigruppo.
- Unità per branca:

| Branca | Età | Ragazzi | Unità |
|---|---|---|---|
| L/C | 8 – 11/12 | Lupetti, Coccinelle | Branco (Lupetti), Cerchio (Coccinelle) |
| E/G | 11/12 – 16 | Esploratori, Guide | Reparto |
| R/S | 16 – 19/21 | Rover, Scolte | Clan, Clan/Fuoco, Fuoco (solo Scolte) |

- Un'unità può essere **mista** (capi unità in diarchia), **monosessuale** (un capo unità, senza
  diarchia) o **parallela** (due unità monosessuali che lavorano quasi come una mista). Il Fuoco è
  solo femminile.
- Ogni unità ha uno **staff** di capi coordinato dai **capi unità**, che ne hanno la responsabilità.
- **Reparto**: unica unità con organizzazione stabile dei ragazzi. Squadriglie **monosessuali**
  (niente diarchia), ciascuna con **Capo Squadriglia** (CSQ) e **Vice Capo Squadriglia** (VCSQ),
  sempre ragazzi della squadriglia.

### 2.2 Zona

- **Responsabili di Zona** (RdZ, diarchia) e **Comitato di Zona**: da 3 a 8 membri eletti, più
  RdZ, **AE di Zona** (nominato dal vescovo, equiparato ai RdZ) e **Consigliere Generale** eletto
  in zona (parola, non voto). Organo esecutivo: attuazione del programma, amministrazione,
  **censimento** (autorizza apertura e censimento di gruppi e unità), formazione e supporto.
- **Comitato allargato**: partecipano senza voto gli incaricati di Zona a branche e settori.
- **Consiglio di Zona** = Comitato + Capigruppo + AE di Gruppo (incaricati senza voto): programmi
  annuali, bisogni formativi, raccordo con Regione e Nazionale.
- **Assemblea di Zona**: membri delle Co.Ca. della zona (più eventuali soci diretti); elegge RdZ,
  Comitato e Consiglieri generali, approva bilanci, almeno una volta l'anno.
- Il Comitato di Zona può avere un proprio codice nei sistemi nazionali (es. `COM ZONA HIRPINIA`):
  **non** è una Comunità Capi.

### 2.3 Regione

- **Assemblea regionale**: tutti i capi e gli AE censiti in regione (o delegati), più i capi
  censiti a livello di zona e regione. Programma regionale, elezioni del Comitato e degli
  incaricati regionali alle branche.
- **Consiglio regionale**: Comitato regionale, RdZ e AE di Zona, incaricati regionali alle
  branche, Consiglieri generali. Azioni prioritarie, programmi, confini delle zone.
- **Comitato regionale** (esecutivo): Responsabile e Responsabile regionale (diarchia), AE
  regionale, da 3 a 6 incaricati di settore (formazione capi, organizzazione, coordinamento
  metodologico). Rapporti istituzionali, vigilanza sulla cooperativa territoriale, bilanci.
- **Segreteria regionale**: personale dipendente con accesso ai dati riservati (ruolo globale
  `segreteria` su Sestante).

## 3. Censimento e identità

- **Codice socio**: identificativo AGESCI del socio, numerico. Non si modifica a mano.
- Il censimento è **annuale**: distinguere l'identità persistente (la persona) dalla fotografia
  annuale (il censimento di quell'anno). L'«anno scout» va da settembre ad agosto; nei dati
  nazionali è spesso indicato con l'anno di chiusura (2026 = 2025/26).
- **Censimento** (dove una persona è censita) e **servizio** (dove presta servizio) sono relazioni
  diverse con fonti diverse: non confonderle.
- Dal 2026/27 il censimento è solo digitale, su **BuonaStrada**.

## 4. Sistemi esterni

| Sistema | Cosa | Accesso |
|---|---|---|
| **Buona Caccia** | gestionale nazionale, eventi, ricerca soci | export già configurati, nessuna API diretta |
| **BuonaStrada** | censimento digitale | export; **non** contiene gli incarichi (ruoli): vanno presi da altra fonte |
| **Google Workspace for Non Profit** | email istituzionali, Drive, Firebase | da valutare progetto per progetto |
| **OneSignal**, **Substack** | newsletter regionale | API / export |

## 5. Trappole note degli export CSV

- riga iniziale `sep=,` da saltare;
- BOM UTF-8: leggere con `utf-8-sig`;
- valori avvolti in `="…"` (formula Excel) da togliere con una regex; le date **non** lo sono;
- virgola finale su ogni riga → campo in più: con pandas `index_col=False` o tagliare la colonna,
  altrimenti tutte le colonne slittano di una;
- persone censite due volte con codici socio diversi: unificare (codice fiscale dove c'è) prima
  di qualunque analisi.
