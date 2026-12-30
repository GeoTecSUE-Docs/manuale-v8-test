---
title: Errori Denuncia Sismica - Regione Lombardia
parent: Errori di validazione
nav_order: 63
description: Errori di validazione specifici per la Denuncia Sismica (DS) - Regione Lombardia con coordinate UTM WGS84 32N, zona sismica e tipologia trasmissione
keywords: [denuncia sismica, DS, Lombardia, zona sismica, coordinate UTM, WGS84 32N, autorizzazione sismica, deposito sismico, procedimento edilizio, privacy checkbox]
IDRegione: 4
IDTipoPratica: 417
Fonte: Manuale
---

# Errori di validazione - Denuncia Sismica
## Regione Lombardia

Guida completa agli errori specifici per la **Denuncia Sismica (DS)** — Regione Lombardia.

---

## Indice sezioni

1. [Relazione a procedimento edilizio](#1-relazione-a-procedimento-edilizio)
2. [Localizzazione dell'intervento](#2-localizzazione-dellintervento)
3. [Coordinate UTM WGS84 32N](#3-coordinate-utm-wgs84-32n)
4. [Zona Sismica](#4-zona-sismica)
5. [Tipologia di trasmissione](#5-tipologia-di-trasmissione)
6. [Descrizione dell'intervento](#6-descrizione-dellintervento)
7. [Privacy](#7-privacy)

---

## 1. Relazione a procedimento edilizio

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'In relazione a procedimento edilizio'.

**Dove si trova**: Sezione "In relazione a procedimento edilizio" → 3 opzioni

**Causa**: Nessuna delle 3 opzioni è selezionata.

**Soluzione**: Seleziona **una delle tre opzioni**:

- "non ancora avviato e per il quale sarà presentata apposita documentazione"
- "avviato congiuntamente alla presente documentazione"
- "già avviato e per il quale è stata presentata apposita documentazione" → inserisci titolo, protocollo e data del procedimento edilizio

---

### Procedimento già avviato

#### ATTENZIONE !  Inserire il titolo del procedimento edilizio (o selezionarlo dalla chiave).

**Causa**: Hai selezionato "già avviato e per il quale è stata presentata apposita documentazione" ma il campo "Titolo e/o comunicazione" è vuoto.

**Soluzione**: Inserisci il titolo del procedimento edilizio già avviato (es. `SCIA`, `Permesso di Costruire`, `CILA`). In alternativa, se la pratica originaria è stata compilata su GeoTecSUE, inserisci la chiave numerica nel campo apposito e premi il tasto verde per precompilare automaticamente tutti e tre i campi.

---

#### ATTENZIONE !  Inserire il protocollo del procedimento edilizio (o selezionarlo dalla chiave).

**Causa**: Hai selezionato "già avviato e per il quale è stata presentata apposita documentazione" e inserito il titolo, ma il campo "Protocollo numero" è vuoto.

**Soluzione**: Inserisci il numero di protocollo del procedimento edilizio già presentato.

---

#### ATTENZIONE !  Inserire la data del protocollo del procedimento edilizio (o selezionarlo dalla chiave).

**Causa**: Hai selezionato "già avviato e per il quale è stata presentata apposita documentazione" e inserito titolo e protocollo, ma il campo "Data" è vuoto.

**Soluzione**: Inserisci la data di protocollo del procedimento edilizio nel campo "Data".

{: .note }
> È presente il datepicker nel modulo, quindi inserire la data tramite il calendario è sufficiente indipendentemente dal formato.

---

## 2. Localizzazione dell'intervento

### ATTENZIONE ! Inserire indirizzo della località di intervento.

**Soluzione**: Spunta "Toponimo mancante" e inseriscilo nel campo testo.

---

### ATTENZIONE ! Selezionare l'indirizzo della località di intervento.

**Soluzione**: Seleziona l'indirizzo dal menu a discesa.

---

### ATTENZIONE ! Inserire CAP della località di intervento.

**Soluzione**: Inserisci le **5 cifre** del CAP.

---

### ATTENZIONE ! Inserire numero civico della località di intervento.

**Soluzione**: Inserisci il numero civico.

---

### ATTENZIONE ! Non è stata selezionato nessun mappale per i fabbricati e i terreni.

**Soluzione**: Aggiungi almeno un fabbricato o terreno, compilalo e salvalo con il **segno di spunta**.

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Destinazione d'Uso'.

**Soluzione**: Seleziona almeno una voce dalla lista "Avente destinazione d'uso".

---

## 3. Coordinate UTM WGS84 32N

Entrambe sono obbligatorie e devono rientrare negli intervalli numerici del sistema di riferimento UTM WGS84 Zona 32N per il territorio lombardo.

---

### ATTENZIONE ! Inserire coordinata X della località di intervento.

**Causa**: Il campo è vuoto.

**Soluzione**: Inserisci la coordinata X (asse Est) dell'intervento nel sistema UTM WGS84 32N. Il valore deve essere compreso tra **430.000 e 700.000** metri.

---

### ATTENZIONE ! La coordinata X deve essere compresa tra 430000 e 700000.

**Causa**: La coordinata X inserita è fuori dall'intervallo valido, oppure il valore inserito non è un numero.

**Soluzione**: Verifica che la coordinata X sia un valore numerico compreso tra **430.000 e 700.000**. Per trovare le coordinate dell'intervento puoi usare il bottone "Calcola Coordinate" presente nel modulo (se abilitato) o rilevare le coordinate da un GIS o dalla cartografia comunale.

{: .note }
> L'intervallo 430.000–700.000 per X corrisponde all'estensione in longitudine del territorio lombardo nel sistema UTM WGS84 Zona 32N. Valori fuori da questo intervallo indicano generalmente un errore di trasposizione (es. coordinate in un sistema di riferimento diverso, cifre scambiate o valore incompleto).

---

### ATTENZIONE ! Inserire coordinata Y della località di intervento.

**Causa**: Il campo è vuoto.

**Soluzione**: Inserisci la coordinata Y (asse Nord) dell'intervento nel sistema UTM WGS84 32N. Il valore deve essere compreso tra **4.800.000 e 5.700.000** metri.

---

### ATTENZIONE ! La coordinata Y deve essere compresa tra 4800000 e 5700000.

**Causa**: La coordinata Y inserita è fuori dall'intervallo valido, oppure il valore non è un numero.

**Soluzione**: Verifica che la coordinata Y sia un valore numerico compreso tra **4.800.000 e 5.700.000**.

{: .note }
> Gli intervalli di validazione delle coordinate (X: 430k-700k; Y: 4800k-5700k) sono identici a quelli usati nelle pratiche CILA, SCIA, PdC e SCA della Regione Lombardia.

---

## 4. Zona Sismica

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Zona Sismica'.

**Dove si trova**: Sezione "Zona Sismica" → 4 opzioni

**Causa**: Nessuna delle 4 opzioni è selezionata.

**Soluzione**: Seleziona **una delle quattro opzioni** corrispondente alla zona sismica del Comune in cui si trova l'immobile:

- "Zona 1 - Livello di pericolosità alto"
- "Zona 2 - Livello di pericolosità medio"
- "Zona 3 - Livello di pericolosità basso"
- "Zona 4 - Livello di pericolosità molto basso"

{: .note }
> La classificazione sismica del Comune è stabilita dall'Ordinanza PCM 3274/2003 e aggiornata con le classificazioni regionali. Per la Lombardia, consultare la [pagina della Regione Lombardia sulla pericolosità sismica](https://www.regione.lombardia.it). La scelta della zona sismica è collegata alla tipologia di trasmissione obbligatoria: Zona 1 e 2 → autorizzazione sismica; Zona 3 e 4 → deposito sismico.

---

## 5. Tipologia di trasmissione

### ATTENZIONE ! Non è stata selezionata nessuna voce per la tipologia di trasmissione.

**Dove si trova**: Sezione "TRASMETTE" → 2 opzioni

**Causa**: Nessuna delle 2 opzioni è selezionata.

**Soluzione**: Seleziona **una delle due opzioni** in base alla zona sismica del Comune:

- "la documentazione relativa all'**istanza di autorizzazione sismica**" *(solo per i Comuni ricadenti in zona 1 e in zona 2)*
- "la documentazione relativa alla **comunicazione di deposito sismico**" *(solo per i Comuni ricadenti in zona 3 e in zona 4)*

{: .note }
> In zona 1-2 (pericolosità alta/media) è obbligatoria l'autorizzazione preventiva; in zona 3-4 (pericolosità bassa/molto bassa) è sufficiente il deposito della documentazione.

---

## 6. Descrizione dell'intervento

### ATTENZIONE !  Inserire la descrizione dell'intervento.

**Dove si trova**: Sezione "Dichiarazioni" → campo multiriga "Descrizione dell'intervento" (max 300 caratteri).

**Causa**: Il campo descrizione è vuoto.

**Soluzione**: Inserisci la descrizione dell'intervento strutturale nel campo multiriga (max **300 caratteri**).

---

## 7. Privacy

### ATTENZIONE ! Non è stata spuntata la voce relativa a 'Rispetto normativa sulla privacy'.

**Dove si trova**: Sezione "Rispetto della normativa sulla privacy" → casella "di aver letto l'informativa sul trattamento dei dati personali pubblicata..."

**Causa**: La casella "di aver letto l'informativa sul trattamento dei dati personali pubblicata..." non è spuntata.

**Soluzione**: Spunta la casella "di aver letto l'informativa sul trattamento dei dati personali pubblicata sul portale istituzionale del Comune".

{: .warning }
> La DS Lombardia è una delle poche pratiche del sistema in cui la **privacy è una casella obbligatoria** da spuntare attivamente — non è solo un testo informativo. Se si dimentica di spuntarla, la validazione fallisce sempre come ultimo controllo, anche se tutti gli altri campi sono corretti.

---

## Prima di premere Valida e Salva

- Seleziona la **relazione a procedimento edilizio**; se il procedimento è già avviato, inserisci **titolo**, **protocollo** e **data** del procedimento (o usa la chiave GeoTecSUE)
- Seleziona **indirizzo**, inserisci **CAP** e **civico**
- Aggiungi almeno un **mappale**
- Seleziona la **destinazione d'uso**
- Inserisci la **coordinata X** (430.000 – 700.000)
- Inserisci la **coordinata Y** (4.800.000 – 5.700.000)
- Seleziona la **zona sismica** (1/2/3/4)
- Seleziona la **tipologia di trasmissione** (autorizzazione zone 1-2 / deposito zone 3-4)
- Inserisci la **descrizione dell'intervento** (max 300 caratteri)
- Spunta la **casella Privacy**

### Errori frequenti

1. **Privacy non spuntata** → essendo l'ultimo controllo, viene segnalata solo dopo che tutti gli altri campi sono corretti; ricordarsi di spuntarla prima di tentare la validazione
2. **Coordinate fuori intervallo o non numeriche** → inserire cifre intere o decimali con punto (non virgola); X tra 430000 e 700000; Y tra 4800000 e 5700000
3. **Procedimento già avviato senza dati** → i tre campi titolo/protocollo/data sono tutti obbligatori; la chiave GeoTecSUE può precompilarli automaticamente
4. **Zona sismica e trasmissione non coerenti** → il sistema non verifica la coerenza tra zona e tipologia; fare attenzione a scegliere la tipologia corretta (autorizzazione per zone 1-2, deposito per zone 3-4)

---

## Non trovi il messaggio?

Guarda gli [errori comuni a tutte le pratiche](errori-validazione.html#errori-comuni) e i [problemi comuni](troubleshooting.html), oppure scrivi all'[assistenza tecnica](assistenza-tecnica.html). Indica il numero della pratica e il messaggio, copiato parola per parola.
