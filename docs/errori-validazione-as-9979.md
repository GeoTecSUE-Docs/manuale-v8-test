---
title: Errori Autorizzazione allo Scarico - Tutte le regioni (Nazionale)
parent: Errori di validazione
nav_order: 62
description: Errori di validazione specifici per l'Autorizzazione allo Scarico di acque reflue domestiche (AS) - Tutte le regioni (D.Lgs. 152/2006)
keywords: [autorizzazione scarico, AS, acque reflue domestiche, D.Lgs. 152/2006, corpo idrico superficiale, strati superficiali sottosuolo, numero scarichi, titolarità, tutte le regioni]
IDRegione: 99        # Fallback (Nazionale)
IDTipoPratica: 9999  # Fallback (Generico)
IDTarget:
  - { Reg: 2, Prat: 79 }  # Piemonte - Autorizzazione allo scarico
  - { Reg: 1, Prat: 179 }  # Valle d'Aosta - Autorizzazione allo scarico
  - { Reg: 3, Prat: 379 } # Liguria - Autorizzazione allo scarico
  - { Reg: 4, Prat: 479 } # Lombardia - Autorizzazione allo scarico
  - { Reg: 6, Prat: 679 } # Veneto - Autorizzazione allo scarico
  - { Reg: 8, Prat: 879 } # Emilia-Romagna - Autorizzazione allo scarico
  - { Reg: 12, Prat: 1279 } # Lazio - Autorizzazione allo scarico
  - { Reg: 13, Prat: 1379 } # Abruzzo - Autorizzazione allo scarico
  - { Reg: 15, Prat: 1579 } # Campania - Autorizzazione allo scarico
  - { Reg: 16, Prat: 1679 } # Basilicata - Autorizzazione allo scarico
  - { Reg: 17, Prat: 1779 } # Puglia - Autorizzazione allo scarico
  - { Reg: 18, Prat: 1879 } # Calabria - Autorizzazione allo scarico
  - { Reg: 19, Prat: 1979 } # Sicilia - Autorizzazione allo scarico
Fonte: Manuale
---

# Errori di validazione - Autorizzazione allo Scarico (A.S.)
## Tutte le regioni (Nazionale)

---

## Indice sezioni

1. [Titolarità dell'intervento](#1-titolarità-dellintervento)
2. [Recapito finale — numero scarichi](#2-recapito-finale--numero-scarichi)
3. [Localizzazione dell'intervento](#3-localizzazione-dellintervento)

---

## 1. Titolarità dell'intervento

### ATTENZIONE ! Specificare la titolarità dell'intervento.

**Dove si trova**: Sezione "Titolarità Intervento" → campo "Specificare se altro"

**Causa**: Il menu ha il valore "altron" (opzione "altro") selezionato ma il campo di specificazione il campo collegato è vuoto.

**Soluzione**: Inserisci la specificazione del titolo di proprietà sull'immobile nel campo "Specificare se altro".

{: .note }
> L'unico controllo è il caso in cui si seleziona "altro": in quel caso il campo di specificazione diventa obbligatorio. Per tutti gli altri valori del menu (proprietario, usufruttuario, ecc.) non viene eseguita nessuna validazione sulla titolarità.

---

## 2. Recapito finale — numero scarichi

Questa è la sezione specifica dell'Autorizzazione allo Scarico. Contiene 3 campi numerici che devono soddisfare un preciso vincolo aritmetico: il totale degli scarichi deve essere uguale alla somma degli scarichi per ciascun recapito finale.

L'elaborazione si interrompe al primo campo mancante.

---

### ATTENZIONE ! Inserire il numero di scarichi.

**Dove si trova**: Sezione "CHIEDE — Recapito finale" → campo "a n° ___ scarico/chi di acque reflue domestiche"

**Causa**: Il campo del numero totale di scarichi è vuoto.

**Soluzione**: Inserisci il numero totale di scarichi di acque reflue domestiche per cui si richiede l'autorizzazione.

---

### ATTENZIONE ! Inserire il numero di corpo idrico superficiale.

**Causa**: Hai scritto il numero totale, ma il campo degli scarichi con recapito in corpo idrico superficiale è vuoto.

**Soluzione**: Inserisci il numero di scarichi con recapito finale in **corpo idrico superficiale**. Se nessuno scarico recapita in corpo idrico superficiale, inserisci **0**.

---

### ATTENZIONE ! Inserire il numero di strati superficiali del sottosuolo.

**Causa**: Hai compilato i primi due campi, ma quello degli scarichi con recapito negli strati superficiali del sottosuolo è vuoto.

**Soluzione**: Inserisci il numero di scarichi con recapito finale negli **strati superficiali del sottosuolo**. Se nessuno scarico recapita nel sottosuolo, inserisci **0**.

---

### ATTENZIONE ! Il numero di scarichi totali non coincide con la somma di 'Corpo idrico superficiale' e 'Strati superficiali del sottosuolo'.

**Causa**: Tutti e tre i campi sono compilati ma il totale non è uguale alla somma degli altri due. Se un tipo di scarico non c'è, scrivi **0**.

**Soluzione**: Correggi i tre valori in modo che la somma dei recapiti coincida con il totale. Esempi:

- Totale `2`, corpo idrico `1`, sottosuolo `1` → (1 + 1 = 2)
- Totale `3`, corpo idrico `2`, sottosuolo `0` → (2 + 0 = 2 ≠ 3) → — correggi il totale a `2` o aumenta un recapito
- Totale `1`, corpo idrico `0`, sottosuolo `0` → (0 + 0 = 0 ≠ 1) — inserire almeno 1 in uno dei recapiti

{: .warning }
> Questo è il controllo aritmetico più caratteristico dell'AS — unico nel sistema GeoTecSUE. Usare solo cifre intere nei tre campi.

---

## 3. Localizzazione dell'intervento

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

## Prima di premere Valida e Salva

- Se nel menu hai scelto "altro": compila il campo "Specificare se altro"
- Inserisci il **numero totale di scarichi**
- Inserisci gli scarichi in **corpo idrico superficiale**, anche `0` se non applicabile
- Inserisci gli scarichi in **strati superficiali del sottosuolo**, anche `0` se non applicabile
- Verifica che **totale = corpo idrico + sottosuolo** prima di inviare
- Seleziona **indirizzo**, inserisci **CAP** e **civico**
- Aggiungi almeno un **mappale**
- Seleziona la **destinazione d'uso**

### Calcolo scarichi — schema

Il vincolo da rispettare è sempre: **N° scarichi totali = N° corpo idrico superficiale + N° strati superficiali sottosuolo**

Esempi di combinazioni valide:

- 1 scarico totale, tutti in corpo idrico: `1 = 1 + 0`
- 1 scarico totale, tutti nel sottosuolo: `1 = 0 + 1`
- 3 scarichi totali, misti: `3 = 2 + 1` oppure `3 = 1 + 2`
- Se lo scarico è unico e va in entrambi i recapiti: non è possibile — ogni scarico recapita in uno solo dei due.

### Errori frequenti

1. **Campo recapito vuoto invece di zero** → se non ci sono scarichi in un recapito, inserire `0`; lasciare il campo vuoto genera l'errore "Inserire il numero..."
2. **Somma sbagliata** → rileggere i tre valori prima di validare; es. 2 scarichi totali ma si inserisce 1+0=1 dimenticando il secondo
3. **Titolarità "altro" senza specificazione** → l'unico controllo sulla titolarità è il campo specificazione quando si sceglie "altro" nel menu

---

## Non trovi il messaggio?

Guarda gli [errori comuni a tutte le pratiche](errori-validazione.html#errori-comuni) e i [problemi comuni](troubleshooting.html), oppure scrivi all'[assistenza tecnica](assistenza-tecnica.html). Indica il numero della pratica e il messaggio, copiato parola per parola.
