---
title: Compilare un'istanza
nav_order: 20
parent: Le mie istanze
description: Guida alla compilazione di una pratica edilizia su GeoTecSUE - salvataggio, validazione, titolare, localizzazione, soggetti coinvolti, pagamenti PagoPA e allegati
keywords: [compilare pratica, inserimento dati, salva, valida e salva, titolare, procuratore, soggetti, localizzazione, mappali, coordinate, allegati, pagamenti PagoPA, IUV, validazione, firma digitale]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Compilare un'istanza

Questa pagina spiega come compilare una pratica, dal primo salvataggio alla validazione. Per creare la pratica, vedi [Creazione di una nuova istanza](nuova-istanza.html). Per spedirla all'Ente, vedi [Inviare un'istanza](inviare-istanza.html).

## In breve

1. Inserisci i dati principali e premi **Salva**. Da questo momento puoi caricare allegati e gestire i pagamenti.
2. Completa le sezioni nell'ordine che preferisci. I campi con lo **sfondo giallo** sono obbligatori.
3. Carica i documenti e associa i pagamenti richiesti.
4. Premi **Valida e Salva**. Se manca qualcosa, il portale te lo indica.
5. Quando la pratica è **Completata**, puoi firmarla e inviarla.

{: .warning }
> Salva la pratica appena hai inserito i primi dati. Prima del primo salvataggio non puoi caricare allegati né gestire i pagamenti, e il salvataggio automatico non è attivo.

---

## I pulsanti in alto

La barra in alto mostra il tipo di pratica, lo **stato** e il **numero** della pratica. Accanto trovi i pulsanti. Sul telefono vedi solo le icone.

![Barra con stato e numero della pratica e i pulsanti Salva, Valida e Salva, Genera la Bozza e Ritorna](../assets/images/compilare/barra-pulsanti.png)

| Pulsante | A cosa serve |
|----------|--------------|
| **Salva** | Salva quello che hai scritto, senza controllarlo |
| **Valida e Salva** | Controlla tutta la pratica e, se è corretta, la salva come **Completata** |
| **Genera la Bozza** | Crea un PDF di prova con i dati già salvati |
| **Ritorna** | Torna alla pagina da cui sei arrivato |

### Salva

Usa **Salva** ogni volta che vuoi, anche se la pratica è incompleta. Appare il messaggio "Salvataggio della pratica avvenuto con successo", con data e ora, e la pratica passa **In compilazione**.

{: .note }
> Se premi **Salva** su una pratica già **Completata**, questa torna **In compilazione**. Prima dell'invio dovrai premere di nuovo **Valida e Salva**.

### Salvataggio automatico

Ogni 10 minuti il portale salva da solo la pratica aperta, se l'hai già salvata almeno una volta ed è **In compilazione**.

Se il salvataggio automatico non riesce, appare un avviso: premi subito **Salva** per non perdere i dati.

### Valida e Salva {#valida-e-salva-pulsante-verde-con-dischetto-e-spunta}

Usa **Valida e Salva** quando hai finito di compilare.

- **Se la pratica è corretta**, viene salvata e passa allo stato **Completata**.
- **Se manca qualcosa**, appare un messaggio che inizia con "ATTENZIONE !" e la pagina si sposta sul punto da correggere.

Il portale segnala **un errore alla volta**: correggilo e premi di nuovo **Valida e Salva**, finché non ci sono altri messaggi.

{: .warning }
> Quando la validazione trova un errore, le ultime modifiche **non vengono salvate**. Se devi interrompere il lavoro, premi **Salva**.

Il significato dei messaggi è spiegato in [Errori di validazione](errori-validazione.html).

### Genera la Bozza

Crea un PDF per rileggere la pratica, anche se incompleta. Il pulsante compare dopo il primo salvataggio.

{: .warning }
> Premi **Salva** prima di generare la bozza: al termine la pagina si ricarica e le modifiche non salvate si perdono.

La bozza serve solo per il controllo: non va firmata né inviata.

### Ritorna

Torna all'[elenco delle istanze](elenco-istanze.html) o, se stai compilando una comunicazione, al [dettaglio della pratica](dettaglio-istanza.html).

{: .warning }
> **Ritorna** non salva. Premi prima **Salva**.

---

## Dati del titolare

È la persona che presenta la pratica. Compila tutti i campi gialli: dati anagrafici, codice fiscale e residenza. PEC, posta elettronica e telefono non sono evidenziati come obbligatori, ma è utile inserirli: la posta elettronica serve anche per creare un pagamento PagoPA.

**Se il titolare è già nella tua anagrafica:**

1. Sceglilo in **Seleziona il richiedente**.
2. Premi **Carica Titolare**.

**Se è nuovo**, puoi conservarlo per le prossime pratiche: spunta **Se la validazione è andata a buon fine, salva il richiedente sulla mia anagrafica**. Vedi [Gestione anagrafiche](gestione-anagrafiche.html).

I dati sono già compilati quando duplichi una pratica o prepari una comunicazione. Controllali e, se serve, correggili.

Se i titolari sono più di uno, inserisci qui il principale e gli altri in [Soggetti coinvolti](#soggetti-coinvolti).

## Dati della ditta, società o ente

Compila questa sezione **solo** se il titolare agisce per conto di una ditta, una società o un ente.

1. Scegli la qualifica in **In qualità di**, per esempio legale rappresentante. I campi della sezione si attivano.
2. Se scegli "Altro", specifica la qualifica nel campo accanto.
3. Inserisci i dati della ditta.

Se il titolare è una persona fisica, lascia **In qualità di** vuoto. La voce "Titolare" significa titolare di una ditta: non sceglierla per un privato.

## Dati del procuratore o delegato

È chi presenta la pratica per conto del titolare. Il portale propone i dati del [tuo profilo](accesso-e-profilo.html#modificare-i-dati-del-profilo).

Se la pratica è presentata da un altro professionista, sceglilo in **Seleziona Proc. / Del.** e premi **Carica Procuratore / Delegato**, oppure correggi i campi a mano.

---

## Dichiarazioni e localizzazione

Le dichiarazioni cambiano in base al tipo di pratica. Leggile e scegli le voci che riguardano il tuo intervento: alcune scelte rendono obbligatori altri campi, documenti o soggetti.

![Sezione Localizzazione dell'intervento: indirizzo, fabbricati, terreni e pulsante Importa da Cartografia](../assets/images/compilare/localizzazione.png)

### Indirizzo

Il Comune e il CAP di solito sono già compilati. Scegli la via dall'elenco e inserisci il numero civico.

**Se la via non è nell'elenco**, spunta **Toponimo mancante** e scrivila nel campo accanto. Se la casella non è disponibile, chiedi all'Ente di aggiungere la via o quale nome usare.

{: .note }
> Prima di spuntare **Toponimo mancante**, controlla che la via non sia nell'elenco con un nome leggermente diverso.

### Dati catastali

Inserisci **almeno un mappale**, tra fabbricati e terreni.

1. Premi **Aggiungi Fabbricato** o **Aggiungi Terreno**.
2. Compila **Foglio** e **Mappale**. Sezione e subalterno servono solo se presenti.
3. Conferma la riga con il pulsante con la **spunta**.

Se l'intervento riguarda più particelle, aggiungile tutte.

{: .note }
> Una **X rossa** a destra della riga indica che il mappale non è verificato in cartografia. Controlla foglio e numero.

### Cartografia

Se l'Ente ha attivato la cartografia, la mappa appare sotto i dati catastali. Seleziona i mappali sulla mappa e premi **Importa da Cartografia**: vengono riportati nella pratica. Puoi anche aprire la mappa a tutto schermo.

### Destinazione d'uso

Scegli almeno una voce. Per sceglierne più di una, tieni premuto **CTRL** mentre fai clic.

### Coordinate

Per i Comuni della **Lombardia** le coordinate sono obbligatorie, nel sistema **UTM - WGS 84 32N**. Non sono latitudine e longitudine in gradi. Se la cartografia è attiva, vengono inserite quando importi i mappali.

---

## Soggetti coinvolti

La sezione contiene di solito tre elenchi: **titolari**, **tecnici incaricati** e **imprese esecutrici**.

![Sezione Soggetti coinvolti con i tre elenchi e i pulsanti Aggiungi](../assets/images/compilare/soggetti-coinvolti.png)

Per aggiungere un soggetto:

1. Premi **Aggiungi** accanto all'elenco giusto.
2. Compila i dati, oppure caricali dalla tua anagrafica.
3. Premi **Salva** in fondo al riquadro. **Annulla** chiude senza aggiungere il soggetto.

Nell'elenco, la **matita** modifica un soggetto e il **cestino** lo rimuove, dopo una conferma.

{: .warning }
> Il pulsante **Salva** del riquadro aggiunge il soggetto. Al termine premi anche **Salva** nella barra in alto, per salvare la pratica.

### Altri titolari

Compila questo elenco solo se la pratica ha più titolari. Il titolare principale non va ripetuto.

### Tecnici incaricati

Per ogni tecnico indica il **ruolo**: progettista, direttore dei lavori, geologo e così via. Se una persona ha più ruoli, spuntali tutti.

I ruoli obbligatori dipendono dal tipo di pratica e di intervento: se ne manca uno, **Valida e Salva** te lo segnala. Se il tecnico sei tu, aggiungiti anche qui, oltre che come procuratore.

### Imprese esecutrici

Inserisci le imprese a cui sono affidati i lavori. In alcune pratiche, come la CILA, puoi dichiarare che i lavori saranno eseguiti in prima persona, senza ditte esterne: in quel caso non devi inserire imprese.

---

## Pagamenti PagoPA

La sezione appare se l'Ente ha attivato i pagamenti PagoPA. I pagamenti sono divisi in due elenchi:

- **obbligatori**: vanno completati, altrimenti la pratica non supera la validazione;
- **facoltativi**: non bloccano la pratica.

![Sezione Pagamenti PagoPA con i pulsanti Ho già uno IUV e Creazione IUV](../assets/images/compilare/pagamenti-pagopa.png)

Ogni pagamento è identificato da un codice, lo **IUV**. Puoi crearlo dal portale o usarne uno che hai già.

{: .note }
> È preferibile creare lo IUV dal portale: il tipo di pagamento è quello giusto e il collegamento con la pratica è automatico.

### Creare lo IUV

1. Premi **Creazione IUV** accanto al pagamento.
2. Controlla i dati di chi paga, ripresi dal titolare, e completa quelli mancanti.
3. Se l'importo non è già stabilito dall'Ente, inseriscilo o sceglilo dall'elenco.
4. Premi **Genera lo IUV**.

Se appare l'avviso che lo IUV è in attesa di essere generato, aspetta qualche minuto e premi il pulsante di aggiornamento, con le **frecce circolari**.

### Usare uno IUV che hai già

1. Premi **Ho già uno IUV**.
2. Inserisci il codice e premi **Associa lo IUV**.

Il portale accetta lo IUV solo se è dello stesso tipo di pagamento, ha un importo uguale o superiore a quello richiesto, non è scaduto e non è già usato in un'altra pratica.

{: .warning }
> Lo **IUV** non è il **codice avviso**. Lo IUV ha di solito 17 cifre; il codice avviso ne ha 18 e inizia con 3.

### Pagare e aggiornare lo stato

1. Premi **Paga con PagoPA**: trovi i dati del pagamento e il pulsante **Stampa avviso**.
2. Paga con l'home banking, un'app abilitata, in banca, in posta o in tabaccheria.
3. Torna nella pratica e premi il pulsante di aggiornamento, con le **frecce circolari**.

Quando il pagamento risulta eseguito, la riga diventa verde. Possono servire alcuni minuti. Per gli altri stati, vedi [Stati PagoPA](appendici/pagopa-stati.html).

Il **cestino** elimina uno IUV creato per errore, se non è ancora stato pagato.

---

## Allegati {#quadro-riepilogativo-della-documentazione}

La sezione **Quadro riepilogativo della documentazione** contiene fino a tre elenchi:

| Elenco | Cosa contiene |
|--------|---------------|
| **Documenti obbligatori** | Senza questi la pratica non supera la validazione |
| **Documenti liberi** | Qualsiasi altro documento vuoi aggiungere |
| **Documenti facoltativi** | Previsti dall'Ente, ma non sempre necessari. Alcuni diventano obbligatori in certi casi: guarda la colonna **Cond. Obbligatorio** |

![Elenco dei documenti obbligatori: lente per aprire il documento, matita se serve la firma, spunta verde se il file è caricato](../assets/images/compilare/documenti-obbligatori.png)

### Caricare un documento

1. Premi la **lente** accanto al documento. Si apre il riquadro con le istruzioni, il tipo di file, l'eventuale obbligo di firma e la dimensione massima.
2. Controlla la **descrizione** del file, già compilata: puoi modificarla ma non lasciarla vuota.
3. Scegli il file, oppure **trascinalo** sul campo.
4. Premi il pulsante **Carica**, con la freccia verso l'alto.

![Riquadro di un documento: istruzioni, descrizione, scelta del file, pulsante Carica e file già caricato con il nome di chi ha firmato](../assets/images/compilare/caricare-documento.png)

Per i documenti liberi parti dal punto 2 e scrivi tu la descrizione.

{: .warning }
> Scegliere il file non basta: il documento è caricato solo dopo aver premuto **Carica**, quando appare il messaggio "Upload del file terminato con successo".

Accanto al documento appare una **spunta verde**. Dal riquadro puoi scaricare il file o eliminarlo con il **cestino**.

Per caricare più file nello stesso documento, per esempio più tavole, ripeti l'operazione per ciascuno.

### Modelli da compilare

Se nella colonna **Modello** c'è il pulsante per scaricare, l'Ente mette a disposizione un modello. Scaricalo, compilalo e caricalo. Vedi [Autocompilazione dei modelli](autocompilazione-modelli.html).

### Documenti da firmare

La **matita** nella colonna **Firma** indica che il documento va firmato digitalmente. Firmalo sul tuo computer prima di caricarlo.

Dopo il caricamento, sotto il nome del file appare **Firmato da**, con il nome del firmatario. Premi **Dettagli** per vedere la data della firma e i dati del certificato.

{: .note }
> Il portale mostra chi ha firmato e controlla che il documento non sia stato modificato dopo la firma. Per verificare che il certificato non sia stato revocato, usa il tuo software di firma.

### Se il caricamento non riesce

| Messaggio | Cosa fare |
|-----------|-----------|
| Procedere con il salvataggio della pratica prima di allegare i file | Premi **Salva** in alto e riprova |
| Descrizione non inserita | Scrivi la descrizione e scegli di nuovo il file |
| Selezionare il file | Scegli il file prima di premere **Carica** |
| Estensione file non consentita | Usa un altro formato, preferibilmente PDF |
| Dimensione del file superiore a ... MB | Riduci il file o dividilo in più parti |
| Il file caricato non risulta del tipo richiesto | Controlla il tipo indicato nel riquadro del documento |
| Il file caricato non risulta firmato | Firma il documento e carica il file firmato |

---

## Dopo la compilazione

Quando la pratica è **Completata**, continua con [Inviare un'istanza](inviare-istanza.html).

Altre pagine utili:

- [Consultare l'elenco delle istanze](elenco-istanze.html)
- [Errori di validazione](errori-validazione.html)
- [Stati di una pratica](nozioni-di-base.html#ciclo-di-vita-di-unistanza)
- [Assistenza tecnica](assistenza-tecnica.html)
