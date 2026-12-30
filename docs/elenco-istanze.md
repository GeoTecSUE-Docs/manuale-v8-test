---
title: Consultare l'elenco delle pratiche
nav_order: 40
parent: Le mie istanze
description: Come consultare e gestire gli elenchi delle pratiche in compilazione, inviate e importate su GeoTecSUE
keywords: [elenco istanze, lista pratiche, compilazione, inviate, importate, filtri, ricerca, ordinamento, stati, nascondere pratiche]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Consultare l'elenco delle pratiche

Per aprirlo, nel menu scegli **Le mie istanze**, poi **Elenco istanze**. La pagina contiene fino a tre elenchi, uno sotto l'altro:

| Elenco | Cosa contiene |
|--------|---------------|
| **Pratiche in fase di compilazione** | Quelle che non hai ancora inviato |
| **Pratiche inviate** | Quelle già trasmesse all'Ente |
| **Pratiche importate** | Quelle presentate prima di GeoTecSUE e recuperate dall'archivio dell'Ente. Compare solo se l'Ente ha attivato la funzione |

Accanto al titolo trovi il numero di pratiche. Premi il titolo per chiudere un elenco e arrivare prima a quello successivo.

{: .note }
> Le righe in *corsivo* sono pratiche di un altro professionista, che ti ha aggiunto tra i [soggetti compilatori](nozioni-di-base.html#soggetti-compilatori-aggiuntivi).

## Cercare e ordinare

Questi comandi ci sono in tutti gli elenchi:

- **Cerca**, sopra la tabella a destra: scrivi un nome, un tipo di pratica o uno stato. L'elenco si aggiorna mentre scrivi.
- **Intestazioni delle colonne**: premile per ordinare; premile di nuovo per invertire l'ordine.
- **Visualizza ... pratiche**: sceglie quante righe mostrare. All'inizio sono 25.

Per vedere il numero della pratica, fermati con il mouse sul **tipo**.

---

## Pratiche in fase di compilazione

![Elenco delle pratiche in compilazione: matita, cestino, persona, PDF, file firmato, Genera, Carica e Invia](../assets/images/istanze/in-compilazione.png)

Da sinistra a destra trovi:

| Comando | A cosa serve |
|---------|--------------|
| **Matita** | Apre la pratica per compilarla |
| **Cestino** | Elimina la pratica, dopo una conferma |
| **Persona** | Aggiunge o toglie i soggetti compilatori. È verde se ce n'è almeno uno |
| **PDF** | Scarica il PDF generato |
| **P7M** | Scarica il file firmato |
| **Genera** | Crea il PDF della pratica |
| **Scelta del file** e freccia | Caricano il file firmato |
| **Invia** | Trasmette la pratica all'Ente |

Le righe **verdi** sono pronte per l'invio. I passi sono spiegati in [Inviare un'istanza](inviare-istanza.html).

### Eliminare una pratica

Premi il **cestino** e conferma.

{: .warning }
> L'eliminazione è definitiva: la pratica e i suoi allegati non si possono recuperare.

Se il cestino è **spento**:

- la pratica ha un codice IUV: apri la pratica ed elimina prima lo IUV. Se è già pagato, vedi [Eliminare una pratica con un pagamento](faq.html#eliminare-con-iuv);
- il tuo ruolo è **Utente Modifica**, che non può eliminare le pratiche.

---

## Pratiche inviate

![Elenco delle pratiche inviate: nascondi, ricevuta, dati della pratica e lente per il dettaglio](../assets/images/istanze/inviate.png)

| Comando | A cosa serve |
|---------|--------------|
| **Occhio** | Nasconde la pratica o la mostra di nuovo |
| **PDF** | Scarica la ricevuta di invio. Se c'è un **orologio**, la ricevuta non è ancora pronta: riprova più tardi |
| **Lente** | Apre il [dettaglio della pratica](dettaglio-istanza.html) |

### Colore delle righe

| Colore | Significato |
|--------|-------------|
| **Giallo** | **Richiesta integrazioni**: l'Ente aspetta dei documenti da te. Apri il dettaglio |
| **Verde** | La pratica è esecutiva |
| **Rosso** | La pratica è conclusa senza esito positivo, per esempio archiviata o in diniego |

Gli altri stati non hanno colore. Vedi [Stati di una pratica](nozioni-di-base.html#ciclo-di-vita-di-unistanza).

### Filtri di ricerca

![Filtri delle pratiche inviate: date, tipo, stato, condivisione, Comune, titolare e chiave](../assets/images/istanze/filtri.png)

1. Compila uno o più campi: valgono tutti insieme.
2. Premi **Filtra i risultati**.
3. Per tornare all'elenco completo, premi **Cancella i filtri**.

| Per trovare... | Compila |
|----------------|---------|
| Le pratiche che aspettano documenti | **Stato della pratica**: Richiesta Integrazioni |
| Le pratiche di un cliente | **Titolare** |
| Le pratiche di un periodo | **Dalla data di invio** e **Alla data di invio** |
| Una pratica precisa | **Chiave della pratica**, cioè il numero di 19 cifre |
| Le pratiche in cui collabori con altri | **Tipo Condivisione** |

### Nascondere una pratica

Per alleggerire l'elenco puoi nascondere le pratiche che non ti servono più. Premi il pulsante con l'**occhio**: la pratica non viene eliminata e per l'Ente non cambia nulla.

Per rivederla, spunta **Includi le pratiche nascoste** e premi **Filtra i risultati**. Per rimetterla nell'elenco, premi il pulsante con l'occhio **rosso**.

---

## Pratiche importate

L'elenco mostra anche la **data di importazione** e la **data di protocollo** originale. I colori e i filtri funzionano come per le pratiche inviate. La **lente** apre il dettaglio.

Il tipo di pratica può avere un nome diverso da quelli di GeoTecSUE, perché arriva dall'archivio dell'Ente. Per aggiungere una pratica, vedi [Importazione pratiche pregresse](non-presenti-geotecsue.html).

---

## Domande frequenti

### Per quanto tempo restano le pratiche?

Le pratiche restano sempre nell'elenco. Gli **allegati** delle pratiche inviate, invece, si possono scaricare solo per [6 mesi](nozioni-di-base.html#un-sistema-di-transito-non-di-archiviazione): conservane una copia.

### Che differenza c'è tra data di registrazione e data di invio?

La **data di registrazione** è il giorno in cui hai creato la pratica. La **data di invio** è il giorno in cui l'hai trasmessa all'Ente.

### Non trovo una pratica che ho appena creato

Se sei uscito dalla compilazione senza premere **Salva**, la pratica non è stata conservata. Negli altri casi svuota il campo **Cerca** e controlla di essere nel portale dell'Ente giusto.
