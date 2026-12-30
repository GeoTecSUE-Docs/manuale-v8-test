---
title: Errori Autorizzazione Vincolo Idrogeologico - Liguria
parent: Errori di validazione
nav_order: 46
description: Errori di validazione specifici per la domanda di Autorizzazione in area soggetta a Vincolo Idrogeologico (AVI) - Regione Liguria
keywords: [vincolo idrogeologico, AVI, Liguria, L.R. 4/99, art. 35, art. 36, movimenti di terreno, variante, autorizzazione precedente, SCIA, DIA, progettista, geologo, altron, titolarità]
IDRegione: 3
IDTipoPratica: 41
Fonte: Manuale
---

# Errori di validazione - Autorizzazione Vincolo Idrogeologico (AVI)
## Regione Liguria

Guida completa agli errori specifici per la domanda di **Autorizzazione ad eseguire movimenti di terreno in area sottoposta a vincolo idrogeologico** ai sensi degli artt. 35 e 36 della L.R. 4/99 — Regione Liguria.

---

## Indice sezioni

1. [Descrizione dell'intervento](#1-descrizione-dellintervento)
2. [Titolarità dell'intervento](#2-titolarità-dellintervento)
3. [Localizzazione dell'intervento](#3-localizzazione-dellintervento)
4. [Riferimenti a precedenti autorizzazioni / SCIA](#4-riferimenti-a-precedenti-autorizzazioni--scia)
5. [Tecnici incaricati — Progettista e Geologo](#5-tecnici-incaricati--progettista-e-geologo)

---

## 1. Descrizione dell'intervento

### ATTENZIONE ! Inserire la Descrizione dell'intervento.

**Dove si trova**: Sezione "Tipo di intervento" in cima al modulo → campo di testo sotto la dicitura "ai sensi degli artt. 35 e 36 della L.R. 4/99 … l'autorizzazione ad eseguire movimenti di terreno in area sottoposta a vincolo idrogeologico connessi ai lavori di"

**Causa**: Non hai inserito la descrizione dei lavori che motivano la richiesta di autorizzazione al vincolo idrogeologico.

**Soluzione**: Inserisci una descrizione chiara e sintetica dei movimenti di terreno e dei lavori connessi nel campo di testo (max **300 caratteri**). Esempi:

- `Scavo per fondazioni di nuovo fabbricato residenziale di mc 450 in area collinare.`
- `Sbancamento per realizzazione strada privata di accesso al lotto, lunghezza 80 m, pendenza 8%.`
- `Livellamento e sistemazione terreno per impianto frutteto, superficie 3000 mq.`

{: .note }
> Se questo campo è vuoto, nessun altro controllo viene eseguito.

---

## 2. Titolarità dell'intervento

### ATTENZIONE ! Inserire la Titolarità dell'intervento.

**Dove si trova**: Sezione "Titolarità dell'intervento" → campo di testo "(Specificare se altro)"

**Causa**: Hai selezionato la voce "altro" nel menu a discesa della titolarità ma non hai compilato il campo di testo libero di specificazione.

**Soluzione**:

1. Verifica la voce selezionata nel menu "di avere titolo alla presentazione di questa pratica edilizia in quanto"
2. Se hai selezionato una voce generica come "altro" o simile (valore interno `altron`), il campo "(Specificare se altro)" diventa obbligatorio
3. Inserisci la specifica del tuo titolo nel campo di testo che si attiva

{: .note }
> Il controllo viene attivato solo se il valore selezionato nel menu a discesa è esattamente `altron` (il valore interno della voce "altro"). Per tutte le altre voci standard del menu (proprietario, locatario, ecc.) questo campo non è richiesto e la validazione passa direttamente alla sezione successiva.

---

## 3. Localizzazione dell'intervento

### ATTENZIONE ! Inserire indirizzo della località di intervento.

**Causa**: "Toponimo mancante" spuntato ma campo indirizzo libero non compilato.

**Soluzione**: Compila il campo di testo che si attiva accanto alla casella "Toponimo mancante".

---

### ATTENZIONE ! Selezionare l'indirizzo della località di intervento.

**Causa**: Nessun indirizzo selezionato dal menu a discesa e "Toponimo mancante" non spuntato.

**Soluzione**: Seleziona un indirizzo dal menu a discesa "Indirizzo (Via, Viale, Piazza, ecc.)", oppure spunta "Toponimo mancante" e inseriscilo manualmente.

---

### ATTENZIONE ! Inserire CAP della località di intervento.

**Causa**: Il campo CAP è vuoto.

**Soluzione**: Inserisci esattamente **5 cifre** nel campo "CAP" (es. `16100`).

{: .warning }
> **Importante**: CAP errato o mancante blocca la generazione IUV PagoPA!

---

### ATTENZIONE ! Inserire numero civico della località di intervento.

**Causa**: Il campo numero civico è vuoto.

**Soluzione**: Inserisci il numero civico nel campo "N. Civico".

---

### ATTENZIONE ! Non è stata selezionato nessun mappale per i fabbricati e i terreni.

**Causa**: Nessun mappale catastale inserito né nella sezione Fabbricati né nella sezione Terreni.

**Soluzione**: Aggiungi almeno un fabbricato o un terreno:

1. Premi "Aggiungi Fabbricato" oppure "Aggiungi Terreno"
2. Compila i campi Sezione, Foglio, Mappale (e Subalterno per i fabbricati)
3. Salva la riga con il **segno di spunta**

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Destinazione d'Uso'.

**Causa**: Nessuna destinazione d'uso selezionata.

**Soluzione**: Seleziona almeno una voce dal campo "Avente destinazione d'uso (CTRL + click per selezionare più voci)".

---

## 4. Riferimenti a precedenti autorizzazioni / SCIA

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Riferimenti a precedenti autorizzazioni rilasciate / SCIA presentate'.

**Dove si trova**: Sezione "Riferimenti a precedenti autorizzazioni rilasciate / SCIA presentate"

**Causa**: Non hai selezionato nessuna delle due opzioni che descrivono la natura della presente istanza.

**Soluzione**: Seleziona **uno dei due scenari**:

- "una nuova attività o un nuovo intervento di modificazione/trasformazione del terreno in area sottoposta a vincolo idrogeologico" → nessun campo aggiuntivo
- **Scenario "Variante a precedente pratica"** — "un'attività o un intervento… in variante a precedente pratica presentata" → si attivano le caselle con i riferimenti della pratica precedente (vedi sotto)

---

### Variante a precedente pratica

Se selezioni lo Scenario "Variante a precedente pratica" si attivano tre caselle, ciascuna con campi data e numero propri. Spunta **almeno uno** delle caselle corrispondente alla pratica precedente a cui la presente è in variante.

#### Autorizzazione rilasciata

#### ATTENZIONE ! Inserire la data.

**Causa**: Hai spuntato la casella "autorizzazione rilasciata in data" ma il campo data è vuoto.

**Soluzione**: Inserisci la data dell'autorizzazione precedente nel campo accanto alla casella nel formato **gg/mm/aaaa**. Puoi usare l'icona calendario.

---

#### ATTENZIONE ! Inserire la data nel formato gg/mm/aaaa. *(autorizzazione)*

**Causa**: Il campo data dell'autorizzazione contiene un valore in formato non valido.

**Soluzione**: Riscrivi nel formato **gg/mm/aaaa** (es. `10/06/2022`, `10-06-2022`).

---

#### ATTENZIONE ! Inserire il numero. *(autorizzazione)*

**Causa**: Hai spuntato la casella autorizzazione e inserito la data, ma il campo "pratica n." è vuoto.

**Soluzione**: Inserisci il numero della pratica dell'autorizzazione precedente nel campo "pratica n.".

---

#### SCIA presentata

#### ATTENZIONE ! Inserire la data. *(SCIA)*

**Causa**: Hai spuntato la casella "Segnalazione Certificata di Inizio Attività presentata in data" ma il campo data SCIA è vuoto.

**Soluzione**: Inserisci la data della SCIA precedente nel campo accanto alla casella nel formato **gg/mm/aaaa**.

---

#### ATTENZIONE ! Inserire la data nel formato gg/mm/aaaa. *(SCIA)*

**Causa**: Il campo data della SCIA contiene un valore in formato non valido.

**Soluzione**: Riscrivi nel formato **gg/mm/aaaa**.

{: .warning }
> Inserire sempre le date in formato gg/mm/aaaa per entrambi i campi.

---

#### ATTENZIONE ! Inserire il numero. *(SCIA)*

**Causa**: Hai spuntato la casella SCIA e inserito la data, ma il campo "pratica n." della SCIA è vuoto.

**Soluzione**: Inserisci il numero della SCIA precedente nel campo "pratica n." accanto al campo data SCIA.

---

#### DIA presentata

{: .warning }
> Se spunti solo questa casella (senza spuntare le caselle "Autorizzazione rilasciata" o "SCIA presentata"), la validazione non richiederà data né numero per la DIA. I dati inseriti vengono comunque salvati ma non verificati.

---

## 5. Tecnici incaricati — Progettista e Geologo

Questa pratica è **l'unica nella piattaforma** che richiede obbligatoriamente **due tecnici con ruoli distinti**: un Progettista e un Geologo. I due controlli sono sequenziali: prima viene verificata la presenza del Progettista, poi quella del Geologo.

---

### ATTENZIONE ! Non è stato selezionato nessun Tecnico come Progettista.

**Dove si trova**: Sezione "Tecnici incaricati" del modulo + scheda "Soggetti coinvolti" → tecnici

**Causa**: Non hai aggiunto nessun tecnico con ruolo **Progettista** (codice `PR`) tra i soggetti coinvolti.

**Soluzione**:

1. Vai alla scheda "Soggetti coinvolti" → sezione "Tecnici"
2. Premi "Aggiungi Tecnico"
3. Seleziona il ruolo "Progettista"
4. Compila i dati del tecnico e salva
5. Torna al modulo AVI, premi di nuovo **Valida e Salva**

---

### ATTENZIONE ! Non è stato selezionato nessun Tecnico come Geologo.

**Dove si trova**: Sezione "Tecnici incaricati" + scheda "Soggetti coinvolti" → tecnici

**Causa**: Non hai aggiunto nessun tecnico con ruolo **Geologo** (codice `GE`) tra i soggetti coinvolti. Questo errore appare solo **dopo** che il Progettista è stato correttamente aggiunto.

**Soluzione**:

1. Vai alla scheda "Soggetti coinvolti" → sezione "Tecnici"
2. Premi "Aggiungi Tecnico"
3. Seleziona il ruolo "Geologo"
4. Compila i dati del tecnico geologo e salva
5. Torna al modulo AVI, premi di nuovo **Valida e Salva**

{: .warning }
> I due controlli sono **sequenziali**: se manca il Progettista, l'errore sul Geologo non viene mostrato. Solo dopo aver aggiunto il Progettista e riprovato a validare comparirà eventualmente l'errore sul Geologo. È necessario aggiungere **entrambe** le figure prima di poter completare la validazione. Verificare di averle entrambe nei Soggetti coinvolti prima di cliccare "Valida e Salva".

---

## Prima di premere Valida e Salva

- Inserisci la **descrizione dell'intervento** (movimenti di terreno, max 300 caratteri)
- Seleziona la **titolarità** dal menu a discesa
- Se selezioni "altro" (`altron`): compila il campo "(Specificare se altro)"
- Seleziona l'**indirizzo** della località (menu a discesa o "Toponimo mancante")
- Inserisci il **CAP** (5 cifre esatte)
- Inserisci il **numero civico**
- Aggiungi almeno un **mappale** (fabbricato o terreno) e salvalo con il **segno di spunta**
- Seleziona la **destinazione d'uso**
- Seleziona il **tipo di istanza** (nuovo intervento o variante)
- **Se variante ("Variante a precedente pratica")**: spunta almeno una tra le caselle "Autorizzazione rilasciata" (autorizzazione) e/o "SCIA presentata" (SCIA), inserendo data e numero per ciascuno spuntato
- Aggiungi il **Progettista** nei Soggetti coinvolti (ruolo `PR`)
- Aggiungi il **Geologo** nei Soggetti coinvolti (ruolo `GE`)
- **Salva** frequentemente

### Errori frequenti

1. **Descrizione intervento vuota** → è il primo controllo; blocca tutto il resto prima ancora della titolarità
2. **Titolarità "altro" senza specificazione** → solo la voce con valore interno `altron` attiva il campo di testo; le voci standard non lo richiedono
3. **Variante senza casella spuntata** → selezionare l'opzione non è sufficiente: occorre spuntare almeno uno delle caselle "Autorizzazione rilasciata" o "SCIA presentata" con data e numero
4. **DIA senza dati** → se spunti solo la voce della DIA, controlla tu data e numero: il portale non segnala se mancano
5. **Geologo mancante** → errore mostrato solo dopo aver corretto quello del Progettista; aggiungere entrambi prima di validare

---

## Non trovi il messaggio?

Guarda gli [errori comuni a tutte le pratiche](errori-validazione.html#errori-comuni) e i [problemi comuni](troubleshooting.html), oppure scrivi all'[assistenza tecnica](assistenza-tecnica.html). Indica il numero della pratica e il messaggio, copiato parola per parola.
