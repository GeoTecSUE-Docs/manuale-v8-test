---
title: Errori Inizio Lavori - Tutte le regioni (Nazionale)
parent: Errori di validazione
nav_order: 42
description: Errori di validazione specifici per la Comunicazione di Inizio Lavori Nazionale - Tutte le regioni (art. 65 e artt. 93/94 D.P.R. 380/2001, D.Lgs. 81/2008)
keywords: [inizio lavori, comunicazione inizio lavori, art. 65 DPR 380/2001, art. 93, art. 94, amianto, piano di lavoro, zona sismica, contributo di costruzione, certificatore energetico, Titolo IV, D.Lgs. 81/2008, direttore lavori, notifica preliminare, nazionale]
IDRegione: 99        # Fallback (Nazionale)
IDTipoPratica: 9999  # Fallback (Generico)
IDTarget:
  - { Reg: 1, Prat: 1101 }  # Valle d'Aosta - Inizio Lavori
  - { Reg: 4, Prat: 4101 }  # Lombardia - Inizio Lavori
  - { Reg: 6, Prat: 6101 } # Veneto - Inizio Lavori
  - { Reg: 8, Prat: 8101 } # Emilia-Romagna - Inizio Lavori
  - { Reg: 12, Prat: 12101 } # Lazio - Inizio Lavori
  - { Reg: 13, Prat: 13101 } # Abruzzo - Inizio Lavori
  - { Reg: 15, Prat: 15101 } # Campania - Inizio Lavori
  - { Reg: 16, Prat: 16101 } # Basilicata - Inizio Lavori
  - { Reg: 17, Prat: 17101 } # Puglia - Inizio Lavori
  - { Reg: 18, Prat: 18101 } # Calabria - Inizio Lavori
  - { Reg: 19, Prat: 19101 } # Sicilia - Inizio Lavori
Fonte: Manuale
---

# Errori di validazione - Comunicazione di Inizio Lavori
## Tutte le regioni (Nazionale)

Guida completa agli errori specifici per la **Comunicazione di Inizio Lavori** applicabile su tutto il territorio nazionale, relativa ai titoli abilitativi edilizi (Permesso di Costruire, SCIA, titolo unico) e alla contestuale dichiarazione degli adempimenti previsti dagli artt. 65, 93, 94 del D.P.R. 380/2001 e dal D.Lgs. 9 aprile 2008, n. 81.

---

## Indice sezioni

1. [Inizio lavori — tipo pratica e data](#1-inizio-lavori--tipo-pratica-e-data)
2. [Localizzazione dell'intervento](#2-localizzazione-dellintervento)
3. [Amianto](#3-amianto)
4. [Interventi strutturali e/o in zona sismica](#4-interventi-strutturali-eo-in-zona-sismica)
5. [Contributo di costruzione](#5-contributo-di-costruzione)
6. [Tecnici incaricati — Certificatore Energetico](#6-tecnici-incaricati--certificatore-energetico)
7. [Impresa esecutrice dei lavori](#7-impresa-esecutrice-dei-lavori)
8. [Tutela salute e sicurezza — Anagrafica responsabile](#8-tutela-salute-e-sicurezza--anagrafica-responsabile)
9. [Tutela salute e sicurezza — Titolo IV D.Lgs. 81/2008](#9-tutela-salute-e-sicurezza--titolo-iv-dlgs-812008)
10. [Direttore Lavori nei soggetti coinvolti](#10-direttore-lavori-nei-soggetti-coinvolti)

---

## 1. Inizio lavori — tipo pratica e data

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Inizio lavori'.

**Dove si trova**: Sezione "Inizio lavori" → 2 opzioni sotto "ai sensi del Regolamento Edilizio Comunale, che i lavori relativi al"

**Causa**: Non hai indicato il tipo di pratica a cui si riferisce l'inizio lavori.

**Soluzione**: Seleziona **una delle due opzioni**:

- **titolo unico pratica** → inserisci numero e data del titolo unico
- **pratica edilizia** → seleziona il tipo pratica dal menu, poi inserisci numero e data

---

### Titolo unico

#### ATTENZIONE ! Campo obbligatorio 'Numero Titolo Unico' non inserito.

**Causa**: Hai selezionato "titolo unico pratica" ma non hai compilato il campo numero.

**Soluzione**: Inserisci il numero del titolo unico nel campo "n." accanto all'opzione.

---

#### ATTENZIONE ! Campo obbligatorio 'Data Titolo Unico' non inserito.

**Causa**: Hai compilato il numero ma non la data del titolo unico.

**Soluzione**: Inserisci la data nel campo "presentata in data" nel formato **gg/mm/aaaa**.

---

### Pratica edilizia

#### ATTENZIONE ! Campo obbligatorio 'Tipo Pratica' non selezionato.

**Causa**: Hai selezionato "pratica edilizia" ma non hai selezionato il tipo dal menu a discesa (il campo interno ha ancora valore "0").

**Soluzione**: Seleziona il tipo di pratica edilizia dal menu a discesa "tipo pratica" (es. Permesso di Costruire, SCIA, SCIA alternativa al PdC).

---

#### ATTENZIONE ! Campo obbligatorio 'Numero Pratica' non inserito.

**Causa**: Hai selezionato il tipo pratica ma non hai compilato il numero.

**Soluzione**: Inserisci il numero della pratica nel campo "n."

---

#### ATTENZIONE ! Campo obbligatorio 'Data Pratica' non inserito.

**Causa**: Hai compilato tipo e numero ma non la data della pratica.

**Soluzione**: Inserisci la data nel campo "presentata in data" nel formato **gg/mm/aaaa**.

---

### Data inizio lavori (comune a entrambe le opzioni)

#### ATTENZIONE ! Campo obbligatorio 'Data Inizio Lavori' non inserito.

**Dove si trova**: Riga "avranno inizio in data" nella sezione Inizio lavori, dopo i campi del tipo pratica

**Causa**: Il campo è vuoto.

**Soluzione**: Inserisci la data prevista di inizio lavori nel formato **gg/mm/aaaa**.

{: .note }
> La data di inizio lavori è sempre obbligatoria, indipendentemente dall'opzione selezionata (titolo unico o pratica edilizia). Si riferisce alla data in cui i lavori avranno effettivamente inizio. Non viene verificato che sia una data futura — il sistema accetta qualsiasi data nel formato corretto.

---

## 2. Localizzazione dell'intervento

### ATTENZIONE ! Inserire indirizzo della località di intervento.

**Soluzione**: Spunta "Toponimo mancante" e inseriscilo nel campo testo.

---

### ATTENZIONE ! Selezionare l'indirizzo della località di intervento.

**Soluzione**: Seleziona l'indirizzo dal menu a discesa oppure usa "Toponimo mancante".

---

### ATTENZIONE ! Inserire CAP della località di intervento.

**Soluzione**: Inserisci le **5 cifre** del CAP.

---

### ATTENZIONE ! Inserire numero civico della località di intervento.

**Soluzione**: Inserisci il numero civico nel campo "N. Civico".

---

### ATTENZIONE ! Non è stata selezionato nessun mappale per i fabbricati e i terreni.

**Soluzione**: Aggiungi almeno un fabbricato o terreno, compilalo e salvalo con il **segno di spunta**.

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Destinazione d'Uso'.

**Soluzione**: Seleziona almeno una voce dalla lista "Avente destinazione d'uso".

---

## 3. Amianto

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Amianto'.

**Dove si trova**: Sezione "Amianto" → 2 opzioni nel testo "che le opere"

**Causa**: Non hai dichiarato se i lavori interessano parti di edifici con presenza di amianto.

**Soluzione**: Seleziona **una delle due opzioni**:

- "non interessano parti di edifici con presenza di fibre di amianto"
- "interessano parti di edifici con presenza di fibre di amianto e che è stato predisposto... il Piano di Lavoro di demolizione o rimozione dell'amianto" → seleziona il opzioni collegate Piano di Lavoro

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Piano di Lavoro'.

**Causa**: Hai selezionato "interessano parti di edifici con presenza di fibre di amianto e che è..." ma non hai indicato lo stato del Piano di Lavoro.

**Soluzione**: Seleziona **una delle due opzioni**:

- "già trasmesso in sede di richiesta del Permesso di Costruire/titolo unico"
- "presentato alla Azienda Sanitaria Locale in data ___" → inserisci la data di presentazione all'ASL

---

### ATTENZIONE ! Campo obbligatorio 'Data presentazione ASL' non inserito.

**Causa**: Hai selezionato "presentato alla Azienda Sanitaria Locale in data ___" ma non hai compilato la data di presentazione del Piano di Lavoro all'ASL.

**Soluzione**: Inserisci nel campo data accanto all'opzione la data in cui il Piano di Lavoro è stato presentato all'Azienda Sanitaria Locale, nel formato **gg/mm/aaaa**.

{: .note }
> Il Piano di Lavoro per la rimozione dell'amianto è previsto dall'art. 256, commi 2 e 5, del D.Lgs. 81/2008. Deve essere predisposto prima dell'inizio dei lavori e presentato all'ASL competente per territorio. La data da inserire è quella di presentazione del piano all'ASL, non quella di approvazione.

---

## 4. Interventi strutturali e/o in zona sismica

Questa sezione contiene **due gruppi di opzioni completamente indipendenti** che devono essere entrambi compilati: il primo riguarda le strutture in cemento armato/metallica (art. 65), il secondo la zona sismica (artt. 93/94). Gli errori di entrambi i gruppi usano lo stesso messaggio generico.

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Interventi strutturali e/o in zona sismica'. (primo gruppo di opzioni — art. 65)

**Dove si trova**: Prima parte della sezione → testo "che l'intervento" → 3 opzioni

**Causa**: Non hai indicato se l'intervento prevede opere in cemento armato o struttura metallica (art. 65 D.P.R. 380/2001).

**Soluzione**: Seleziona **una delle tre opzioni**:

- "non prevede la realizzazione di opere di conglomerato cementizio armato, normale e precompresso ed a struttura metallica"
- "prevede la realizzazione di opere di conglomerato cementizio armato... la documentazione tecnica relativa alla denuncia di cui all'articolo 65... è già stata depositata con prot. ___ in data ___" → inserisci n. protocollo + data
- "prevede la realizzazione di opere di conglomerato cementizio armato... la documentazione tecnica relativa alla denuncia di cui all'articolo 65 verrà depositata prima dell'inizio delle opere strutturali"

---

#### ATTENZIONE ! Campo obbligatorio 'Numero Protocollo' non inserito. (art. 65, denuncia già depositata)

**Causa**: Hai selezionato "prevede la realizzazione di opere di conglomerato cementizio armato... la..." (denuncia art. 65 già depositata) ma non hai inserito il numero di protocollo.

**Soluzione**: Inserisci il numero di protocollo della denuncia nel campo "prot." accanto all'opzione.

---

#### ATTENZIONE ! Campo obbligatorio 'Data Protocollo' non inserito. (art. 65, denuncia già depositata)

**Causa**: Hai inserito il numero ma non la data di deposito.

**Soluzione**: Inserisci la data nel campo "in data" nel formato **gg/mm/aaaa**.

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Interventi strutturali e/o in zona sismica'. (secondo gruppo di opzioni — artt. 93/94)

**Dove si trova**: Seconda parte della sezione → testo "e che l'intervento" → 4 opzioni

**Causa**: Non hai indicato se l'intervento è soggetto a denuncia o autorizzazione sismica (artt. 93/94 D.P.R. 380/2001).

**Soluzione**: Seleziona **una delle quattro opzioni**:

- "non prevede opere da denunciare o autorizzare ai sensi degli articoli 93 e 94 del d.P.R. n. 380/2001 o della corrispondente normativa regionale"
- "prevede opere in zona sismica da denunciare ai sensi dell'articolo 93... e la relativa denuncia dei lavori in zona sismica è già stata depositata con prot. ___ in data ___" → inserisci n. protocollo + data
- "prevede opere in zona sismica da denunciare ai sensi dell'articolo 93... e la relativa denuncia dei lavori in zona sismica verrà depositata prima dell'inizio delle opere strutturali"
- "prevede opere strutturali soggette ad autorizzazione sismica ai sensi dell'articolo 94..." → seleziona il opzioni collegate autorizzazione sismica

---

#### ATTENZIONE ! Campo obbligatorio 'Numero Protocollo' non inserito. (art. 93, denuncia già depositata)

**Causa**: Hai selezionato "prevede opere in zona sismica da denunciare ai sensi dell'articolo 93... e..." (denuncia art. 93 già depositata) ma non hai inserito il numero di protocollo.

**Soluzione**: Inserisci il numero nel campo "prot." accanto all'opzione "prevede opere in zona sismica da denunciare ai sensi dell'articolo 93... e...".

---

#### ATTENZIONE ! Campo obbligatorio 'Data Protocollo' non inserito. (art. 93, denuncia già depositata)

**Causa**: Manca la data di deposito della denuncia sismica.

**Soluzione**: Inserisci la data nel campo "in data" nel formato **gg/mm/aaaa**.

---

#### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Autorizzazione Sismica'.

**Causa**: Hai selezionato "prevede opere strutturali soggette ad autorizzazione sismica ai sensi..." (autorizzazione sismica art. 94) ma non hai indicato se l'autorizzazione è allegata o già ottenuta.

**Soluzione**: Seleziona **una delle due opzioni**:

- "si allega la documentazione necessaria per il rilascio dell'autorizzazione sismica"
- "la relativa autorizzazione è già stata ottenuta con prot. ___ in data ___" → inserisci n. protocollo + data

---

#### ATTENZIONE ! Campo obbligatorio 'Numero Protocollo' non inserito. (art. 94, autorizzazione già ottenuta)

**Causa**: Hai selezionato "la relativa autorizzazione è già stata ottenuta con prot. ___ in data ___" ma non hai inserito il numero di protocollo.

**Soluzione**: Inserisci il numero nel campo "prot." accanto all'opzione "la relativa autorizzazione è già stata ottenuta con prot. ___ in data ___".

---

#### ATTENZIONE ! Campo obbligatorio 'Data Protocollo' non inserito. (art. 94, autorizzazione già ottenuta)

**Causa**: Manca la data dell'autorizzazione sismica.

**Soluzione**: Inserisci la data nel formato **gg/mm/aaaa**.

---

## 5. Contributo di costruzione

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Contributo di costruzione'.

**Dove si trova**: Sezione "Contributo di costruzione" → 2 opzioni

**Causa**: Non hai dichiarato se il contributo di costruzione è dovuto.

**Soluzione**: Seleziona **una delle due opzioni**:

- "è a titolo gratuito"
- "è a titolo oneroso e pertanto allega la ricevuta della prima rata del costo di costruzione"

---

## 6. Tecnici incaricati — Certificatore Energetico

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Tecnici incaricati'.

**Dove si trova**: Sezione "Tecnici incaricati" → 2 opzioni relativi al Certificatore Energetico

**Causa**: Non hai dichiarato la situazione del Certificatore Energetico.

**Soluzione**: Seleziona **una delle due opzioni**:

- "di non aver nominato il Certificatore Energetico in quanto le opere previste non sono soggette all'applicazione dell'articolo 125 del d.P.R. n. 380/2001 e del d.lgs. n. 192/2005"
- "di aver nominato il Certificatore Energetico ai sensi della LR 13/2007 e D.G.R. 4/08/2009 n. 45-11965"

{: .note }
> La scelta tra le due opzioni dipende dalla tipologia e dall'entità dell'intervento. Gli interventi di nuova costruzione e quelli di ristrutturazione rilevante sono in genere soggetti alla certificazione energetica. Per interventi di manutenzione ordinaria o straordinaria di modesta entità, si sceglie generalmente "di non aver nominato il Certificatore Energetico in quanto le opere...".

---

## 7. Impresa esecutrice dei lavori

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Impresa esecutrice dei lavori'.

**Causa**: Non hai indicato chi eseguirà i lavori.

**Soluzione**: Seleziona **una delle due opzioni**:

- "che i lavori saranno eseguiti dalla/e impresa/e indicata/e alla sezione 3 dell'allegato 'SOGGETTI COINVOLTI'"
- "che, in quanto opere di modesta entità che non interessano le specifiche normative di settore, i lavori saranno eseguiti in prima persona, senza alcun affidamento a ditte esterne"

---

## 8. Tutela salute e sicurezza — Anagrafica responsabile

La sezione "Tutela della salute e della sicurezza nei luoghi di lavoro" richiede l'anagrafica completa del committente o responsabile dei lavori.

---

### ATTENZIONE ! Inserire il Cognome.

**Dove si trova**: Sezione "Tutela della salute e della sicurezza nei luoghi di lavoro" → campo

**Causa**: Il campo Cognome del committente/responsabile dei lavori è vuoto.

**Soluzione**: Inserisci il cognome del soggetto che sottoscrive la dichiarazione di sicurezza (committente o responsabile dei lavori).

---

### ATTENZIONE ! Inserire il Nome.

**Soluzione**: Inserisci il nome nel campo corrispondente.

---

### ATTENZIONE ! Inserire la Città.

**Dove si trova**: Sezione "Residenza" all'interno della tutela sicurezza → campo

**Soluzione**: Inserisci la città di residenza del committente/responsabile.

---

### ATTENZIONE ! Inserire la Provincia.

**Soluzione**: Inserisci la sigla della provincia (2 caratteri, es. `TO`).

---

### ATTENZIONE ! Inserire l'Indirizzo.

**Soluzione**: Inserisci l'indirizzo di residenza nel campo "Indirizzo".

---

### ATTENZIONE ! Inserire il Civico.

**Soluzione**: Inserisci il numero civico nel campo "Civico".

---

### ATTENZIONE ! Inserire il CAP.

**Soluzione**: Inserisci le 5 cifre del CAP nel campo "CAP".

---

### ATTENZIONE ! Inserire la PEC/Posta Elettronica.

**Soluzione**: Inserisci l'indirizzo email o PEC nel campo "PEC/Posta Elettronica".

---

### ATTENZIONE ! Inserire il Telefono fisso/Cellulare.

**Soluzione**: Inserisci un recapito telefonico nel campo "Telefono fisso/Cellulare".

{: .note }
> Inserire il ruolo corretto è comunque importante per la correttezza documentale.

---

## 9. Tutela salute e sicurezza — Titolo IV D.Lgs. 81/2008

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Tutela della salute e della sicurezza nei luoghi di lavoro'.

**Causa**: Non hai indicato se l'intervento ricade nell'ambito del Titolo IV del D.Lgs. 81/2008.

**Soluzione**: Seleziona **una delle due opzioni**:

- "non ricade nell'ambito di applicazione del Titolo IV del d.lgs. n. 81/2008"
- "ricade nell'ambito di applicazione del Titolo IV del d.lgs. n. 81/2008 e pertanto:" → seleziona documentazione imprese

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Documentazione Imprese Esecutrici'.

**Causa**: Hai selezionato "ricade nell'ambito di applicazione del Titolo IV del d.lgs. n. 81/2008 e..." ma non hai specificato la situazione della documentazione delle imprese.

**Soluzione**: Seleziona **una delle due opzioni** (consultare la tabella riepilogativa nel modulo):

- "dichiara che l'entità presunta del cantiere è inferiore a 200 uomini-giorno ed i lavori non comportano i rischi particolari di cui all'allegato XI del d.lgs. n. 81/2008 e di aver verificato..." (certificato CCIAA, DURC, autocertificazione contratto collettivo)
- "dichiara che l'entità presunta del cantiere è pari o superiore a 200 uomini-giorno o i lavori comportano i rischi particolari di cui all'allegato XI..." → seleziona notifica preliminare

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Notifica preliminare'.

**Causa**: Hai selezionato "dichiara che l'entità presunta del cantiere è pari o superiore a 200..." (≥ 200 UG o rischi particolari) ma non hai indicato se la notifica preliminare è dovuta.

**Soluzione**: Seleziona **una delle due opzioni**:

- "dichiara che l'intervento non è soggetto all'invio della notifica"
- "dichiara che l'intervento è soggetto all'invio della notifica e pertanto" → seleziona modalità notifica

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Comunicazione/Estremi Notifica'.

**Causa**: Hai indicato che la notifica è dovuta ma non hai specificato se viene allegata o se si comunicano gli estremi di una notifica già trasmessa.

**Soluzione**: Seleziona **una delle due opzioni**:

- "allega alla presente comunicazione la notifica, il cui contenuto sarà riprodotto su apposita tabella, esposta in cantiere..."
- "indica gli estremi della notifica, già trasmessa in data ___ con prot./cod. ___" → inserisci data + protocollo notifica

---

### ATTENZIONE ! Campo obbligatorio 'Data estremi notifica' non inserito.

**Causa**: Hai selezionato "indica gli estremi della notifica, già trasmessa in data ___ con..." ma non hai inserito la data di trasmissione.

**Soluzione**: Inserisci nel campo data la data in cui la notifica preliminare è stata trasmessa, nel formato **gg/mm/aaaa**.

---

### ATTENZIONE ! Campo obbligatorio 'Prot. estremi notifica' non inserito.

**Causa**: Hai inserito la data ma non il numero di protocollo/codice della notifica.

**Soluzione**: Inserisci nel campo "con prot./cod." il numero di protocollo o codice identificativo della notifica preliminare già trasmessa.

---

## 10. Direttore Lavori nei soggetti coinvolti

### ATTENZIONE ! Non è stata selezionato nessun Tecnico come Direttore Lavori.

**Causa**: Nessun tecnico con ruolo **DR (Direttore Lavori)** è presente tra i soggetti coinvolti della pratica principale a cui è collegata questa comunicazione di inizio lavori.

**Soluzione**: Vai alla pratica principale → "Soggetti coinvolti" → "Tecnici" → aggiungi un tecnico con ruolo **DR – Direttore Lavori** (delle opere architettoniche).

{: .note }
> Il Direttore Lavori è obbligatorio per tutte le tipologie di lavori oggetto di comunicazione di inizio lavori. Il controllo avviene sui soggetti della pratica principale (Permesso di Costruire, SCIA, ecc.) a cui questa comunicazione è collegata, non su soggetti inseriti direttamente nella comunicazione stessa.

---

## Prima di premere Valida e Salva

- Seleziona il **tipo di riferimento** (titolo unico o pratica edilizia) e compila i campi relativi
- Inserisci la **data di inizio lavori** (gg/mm/aaaa)
- Seleziona **indirizzo**, inserisci **CAP** e **civico**
- Aggiungi almeno un **mappale**
- Seleziona la **destinazione d'uso**
- Seleziona la voce **amianto** (e il piano di lavoro se con amianto, e la data ASL se presentato)
- Seleziona la voce **art. 65** (cemento/metallo): no / già depositato con n.+data / verrà depositato
- Seleziona la voce **artt. 93/94** (sismica): no / già depositato / verrà depositato / autorizzazione art. 94 (con eventuali sotto-selezioni)
- Seleziona il **contributo di costruzione** (gratuito o oneroso)
- Seleziona la voce **certificatore energetico** (nominato o non necessario)
- Seleziona la voce **impresa esecutrice** (soggetti coinvolti o in proprio)
- Compila l'**anagrafica del committente/responsabile lavori** (cognome, nome, città, provincia, indirizzo, civico, CAP, email, telefono)
- Seleziona la voce **Titolo IV** e completa le sotto-dichiarazioni se applicabile
- Verifica che la pratica principale abbia un **Direttore Lavori (DR)** nei soggetti coinvolti

### Gerarchia della sezione Interventi strutturali

La sezione "Interventi strutturali e/o in zona sismica" ha **due gruppi di opzioni separati** che devono essere entrambi compilati. Il primo riguarda le strutture in cemento armato/metallo (art. 65), il secondo riguarda la zona sismica (artt. 93/94). Un errore su uno dei due group genera lo stesso messaggio generico "Non è stata selezionata nessuna voce per 'Interventi strutturali e/o in zona sismica'." — verificare entrambi i gruppi.

### Errori frequenti

1. **Data pratica e numero pratica confusi con la data di inizio lavori** → nella sezione a) ci sono fino a 3 date distinte: n./data del titolo di riferimento + data inizio lavori; la data inizio lavori è sempre l'ultima del gruppo ed è separata visivamente
2. **Secondo gruppo di opzioni sismico non compilato** → dopo aver selezionato l'opzione art. 65 ci si dimentica del secondo gruppo artt. 93/94 che genera un errore identico; scorri la sezione per verificare entrambi i gruppi
3. **Anagrafica responsabile lavori parziale** → la sezione tutela sicurezza chiede 9 campi obbligatori prima della selezione del Titolo IV; spesso ci si ferma a compilare solo cognome e nome
4. **Nessun DR nei soggetti coinvolti della pratica principale** → l'errore Direttore Lavori si riferisce ai soggetti della pratica madre (PdC, SCIA) non alla comunicazione stessa; verificare prima di compilare la comunicazione di inizio lavori
5. **Struttura a 4 livelli Titolo IV non completata** → dopo aver selezionato ≥ 200 UG occorre selezionare anche notifica → modalità notifica; se si sceglie "estremi notifica" occorre inserire data + protocollo

---

## Non trovi il messaggio?

Guarda gli [errori comuni a tutte le pratiche](errori-validazione.html#errori-comuni) e i [problemi comuni](troubleshooting.html), oppure scrivi all'[assistenza tecnica](assistenza-tecnica.html). Indica il numero della pratica e il messaggio, copiato parola per parola.
