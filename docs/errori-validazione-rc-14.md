---
title: Errori Richiesta Certificazione - Piemonte
parent: Errori di validazione
nav_order: 47
description: Errori di validazione specifici per la Richiesta di Certificazione edilizio-urbanistica (RC) - Regione Piemonte
keywords: [richiesta certificazione, RC, Piemonte, art. 3 DPR 380/2001, pertinenza, lusso, D.M. 02/08/1969, L. 122/89, tipologia intervento, certificato, riferimento pratica, multipratica]
IDRegione: 2         # Piemonte
IDTipoPratica: 14
Fonte: Manuale
---

# Errori di validazione - Richiesta di Certificazione (RC)
## Regione Piemonte

Guida completa agli errori specifici per la **Richiesta di Certificazione edilizio-urbanistica** ai sensi dell'art. 3, comma 1, del D.P.R. 380/2001 e s.m.i. — Regione Piemonte.

---

## Indice sezioni

1. [Riferimenti alla pratica edilizia](#1-riferimenti-alla-pratica-edilizia)
2. [Localizzazione dell'intervento](#2-localizzazione-dellintervento)
3. [Tipologia di certificato richiesto](#3-tipologia-di-certificato-richiesto)

---

## 1. Riferimenti alla pratica edilizia

Questa sezione funziona in due modalità alternative, attivate automaticamente dal sistema. L'utente non sceglie la modalità: viene determinata dal contesto della pratica.

---

### Modalità C — Comunicazione (riga singola precompilata)

Questi campi appaiono quando la richiesta è collegata a una comunicazione già esistente.

---

#### ATTENZIONE ! Inserire la descrizione della pratica. *(modalità C — campo testo)*

**Causa**: Il campo (testo libero, visibile solo in alcuni casi della modalità C) è vuoto.

**Soluzione**: Inserisci la descrizione del tipo di pratica nel campo apposito. In modalità C questo campo di solito è precompilato dal sistema; se risulta vuoto, verifica che la pratica di riferimento sia stata correttamente collegata prima di aprire questo modulo.

---

#### ATTENZIONE ! Selezionare la descrizione della pratica. *(menu a discesa)*

**Causa**: Il menu a discesa è a indice 0 (nessuna selezione).

**Soluzione**: Seleziona il tipo di pratica dal menu a discesa "tipo pratica". In modalità C questo menu è di solito precompilato dal sistema; se risulta vuoto, verifica il collegamento con la pratica di origine.

---

#### ATTENZIONE ! Inserire il numero della pratica.

**Causa**: Il campo "n." (numero pratica) è vuoto.

**Soluzione**: Inserisci il numero della pratica edilizia di riferimento nel campo "n.".

---

#### ATTENZIONE ! Inserire la data di realizzazione dell'opera.

**Dove si trova**: Campo "presentata in data" nella riga della modalità C

**Causa**: Il campo data della pratica è vuoto.

**Soluzione**: Inserisci la data nel campo "presentata in data" nel formato **gg/mm/aaaa**.

{: .warning }
> Il campo da compilare è inequivocabilmente quello della data accanto al numero pratica.

---

#### ATTENZIONE ! Inserire la data nel formato gg/mm/aaaa. *(modalità C)*

**Causa**: La data inserita nel campo "presentata in data" della modalità C non è in formato valido.

**Soluzione**: Riscrivi nel formato **gg/mm/aaaa** (es. `10/06/2023`, `10-06-2023`).

---

### Modalità P — Pratica (fino a tre righe editabili)

Queste righe appaiono quando la richiesta è presentata da sola, senza una comunicazione collegata. Hai **tre righe** a disposizione: compilane almeno una.

---

#### ATTENZIONE ! Selezionare la descrizione della pratica. *(modalità P)*

**Causa**: Non hai scelto il tipo di pratica in nessuna delle tre righe.

**Soluzione**: Seleziona il tipo di pratica in **almeno una** delle tre righe disponibili dal menu "tipo pratica". Per le righe rimanenti, se non servono, lascia la menu non compilati — verranno ignorate dalla validazione.

---

#### ATTENZIONE ! Inserire il numero della pratica. *(modalità P)*

**Causa**: Hai selezionato il tipo di pratica in una riga (`_P1`, `_P2` o `_P3`) ma non hai compilato il campo "n." della stessa riga.

**Soluzione**: Inserisci il numero della pratica edilizia nel campo "n." della riga in cui hai selezionato il tipo pratica. La riga con il menu compilato e campo numero vuoto blocca la validazione.

---

#### ATTENZIONE ! Inserire la data della pratica. *(modalità P)*

**Causa**: Hai selezionato tipo e numero di pratica in una riga ma non hai compilato il campo "presentata in data".

**Soluzione**: Inserisci la data nel campo "presentata in data" della riga corrispondente, nel formato **gg/mm/aaaa**.

---

#### ATTENZIONE ! Inserire la data nel formato gg/mm/aaaa. *(modalità P)*

**Causa**: La data inserita in una delle righe attive (`_P1`, `_P2` o `_P3`) non è in formato valido.

**Soluzione**: Riscrivi nel formato **gg/mm/aaaa** (es. `10/06/2023`, `10-06-2023`).

---

## 2. Localizzazione dell'intervento

### ATTENZIONE ! Inserire indirizzo della località di intervento.

**Causa**: "Toponimo mancante" spuntato ma campo indirizzo libero non compilato.

**Soluzione**: Compila il campo di testo che si attiva accanto alla casella "Toponimo mancante".

---

### ATTENZIONE ! Selezionare l'indirizzo della località di intervento.

**Causa**: Nessun indirizzo selezionato dal menu a discesa e "Toponimo mancante" non spuntato.

**Soluzione**: Seleziona un indirizzo dal menu a discesa oppure spunta "Toponimo mancante" e inseriscilo manualmente.

---

### ATTENZIONE ! Inserire CAP della località di intervento.

**Causa**: Il campo CAP è vuoto.

**Soluzione**: Inserisci esattamente **5 cifre** nel campo "CAP" (es. `10121`).

{: .warning }
> **Importante**: CAP errato o mancante blocca la generazione IUV PagoPA!

---

### ATTENZIONE ! Inserire numero civico della località di intervento.

**Causa**: Il campo numero civico è vuoto.

**Soluzione**: Inserisci il numero civico nel campo "N. Civico".

---

### ATTENZIONE ! Non è stata selezionato nessun mappale per i fabbricati e i terreni.

**Causa**: Nessun mappale catastale inserito.

**Soluzione**: Aggiungi almeno un fabbricato o un terreno:

1. Premi "Aggiungi Fabbricato" oppure "Aggiungi Terreno"
2. Compila i campi Sezione, Foglio, Mappale (e Subalterno per i fabbricati)
3. Salva la riga con il **segno di spunta**

---

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Destinazione d'Uso'.

**Causa**: Nessuna destinazione d'uso selezionata.

**Soluzione**: Seleziona almeno una voce dal campo "Avente destinazione d'uso (CTRL + click per selezionare più voci)".

---

## 3. Tipologia di certificato richiesto

### ATTENZIONE ! Non è stata selezionata nessuna voce per 'Tipologia di certificato'.

**Dove si trova**: Sezione "CHIEDE" → opzione del tipo di certificato

**Causa**: Non hai selezionato il tipo di certificazione richiesta.

**Soluzione**: Seleziona **uno dei tre tipi di certificato** disponibili:

- "la tipologia di intervento edilizio in cui ricade la pratica edilizia inviata con riferimento alle definizioni di cui all'art. 3 c. 1 del D.P.R. 380/2001 e s.m.i." — certifica la categoria di intervento (manutenzione ordinaria, straordinaria, ristrutturazione, nuova costruzione, ecc.)
- "pertinenza ai sensi dell'art. 11 c. 2 legge 122/89 e s.m.i." — certifica che l'opera è pertinenza di un immobile principale
- "caratteristiche di lusso di cui al D.M. 02/08/1969" — certifica le caratteristiche di lusso dell'immobile ai fini fiscali

{: .note }
> La scelta del tipo di certificato determina la natura del provvedimento che l'ufficio SUE emetterà. Selezionare la voce coerente con la finalità della richiesta (es. per agevolazioni fiscali prima casa: "tipologia di intervento"; per detrazioni parcheggi pertinenziali: "pertinenza art. 11 L. 122/89"). In caso di dubbio, consultare l'ufficio SUE prima di presentare la domanda.

---

## Prima di premere Valida e Salva

**Modalità C** (riga precompilata — pratica collegata):

- Verifica che la **descrizione tipo pratica** sia presente (precompilata dal sistema)
- Verifica che il **numero pratica** sia presente (precompilato)
- Verifica che la **data pratica** sia presente e in formato gg/mm/aaaa (precompilata)

**Modalità P** (righe editabili — pratica autonoma):

- Scegli il **tipo pratica** in almeno una delle tre righe
- Per ogni riga con il menu compilato: inserisci **numero** e **data** (gg/mm/aaaa)
- Le righe con il menu vuoto vengono ignorate: non è necessario compilarle

**Entrambe le modalità**:

- Seleziona l'**indirizzo** della località (menu a discesa o "Toponimo mancante")
- Inserisci il **CAP** (5 cifre esatte)
- Inserisci il **numero civico**
- Aggiungi almeno un **mappale** (fabbricato o terreno) e salvalo con il **segno di spunta**
- Seleziona la **destinazione d'uso**
- Seleziona la **tipologia di certificato** (una delle tre opzioni)
- **Salva** frequentemente

### Logica di validazione modalità P

La validazione della modalità P è **selettiva**: non richiede che tutte e tre le righe siano compilate, ma che almeno una lo sia. L'algoritmo funziona così:

| Situazione | Risultato |
|---|---|
| Non hai scelto il tipo di pratica in nessuna delle tre righe.
| Solo P1 selezionata, P2 e P3 a zero | OK se P1 ha numero e data validi |
| P1 e P3 selezionate, P2 a zero | Verifica numero e data di P1 e P3; P2 ignorata |
| P2 selezionata senza numero | Errore: "Inserire il numero della pratica" |

### Errori frequenti

1. **Modalità non riconosciuta** → se i campi appaiono disabilitati (grigi), si è in modalità C: i valori sono precompilati dal sistema; verificare che la pratica di riferimento sia correttamente collegata
2. **Nessun tipo di pratica scelto** → compila almeno una delle tre righe
3. **Riga selezionata senza numero o data** → in modalità P, ogni riga con il menu compilato richiede entrambi i campi
4. **Nessuna opzione certificato** → la sezione "CHIEDE" è l'ultimo controllo ma spesso dimenticata perché visivamente separata dalla sezione pratica

---

## Non trovi il messaggio?

Guarda gli [errori comuni a tutte le pratiche](errori-validazione.html#errori-comuni) e i [problemi comuni](troubleshooting.html), oppure scrivi all'[assistenza tecnica](assistenza-tecnica.html). Indica il numero della pratica e il messaggio, copiato parola per parola.
