---
title: Nozioni di base
nav_order: 20
parent: Introduzione
description: Concetti fondamentali di GeoTecSUE - tipologie di istanze, ciclo di vita e gestione dei professionisti
keywords: [istanza, pratica, comunicazione, integrazione, ciclo di vita, stati, professionista principale, soggetti compilatori, amministratore, utente modifica, retention, scadenza allegati]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Nozioni di base

GeoTecSUE è il portale con cui i professionisti inviano le pratiche edilizie allo Sportello Unico dell'Ente. Questa pagina spiega le parole e le regole che trovi in tutto il manuale.

## In breve

- Una **pratica** avvia un procedimento. **Comunicazioni** e **integrazioni** si aggiungono a una pratica già inviata.
- Puoi inviare comunicazioni solo dopo che l'Ente ha **registrato** la pratica.
- I tuoi allegati restano sul portale per **6 mesi**: conservane una copia.
- Per l'Ente il referente è sempre il **professionista principale**, anche se la pratica è condivisa con altri.

---

## Un sistema di transito, non di archiviazione

GeoTecSUE trasmette i documenti, ma non li conserva per sempre.

| Documento | Fino a quando si può scaricare |
|-----------|--------------------------------|
| Allegati che hai caricato tu | 6 mesi dalla registrazione |
| Documenti dell'Ente | Senza scadenza |
| Ricevute | Senza scadenza |
| Dati della pratica | Senza scadenza |

{: .warning }
> Dopo 6 mesi gli allegati vengono eliminati. Conserva sempre una copia di quello che invii.

---

## Tipologie di istanze

Ogni istanza ha un **numero di 19 cifre**, chiamato anche **chiave**. Viene assegnato alla creazione e non cambia mai.

### Pratica

Avvia un procedimento autonomo. Esempi: Permesso di Costruire, SCIA, CILA, Autorizzazione Paesaggistica.

### Comunicazione

Informa l'Ente di un evento che riguarda una pratica già inviata. Esempi: inizio lavori, fine lavori. Si crea dal [dettaglio della pratica](dettaglio-istanza.html#comunicazioni-verso-lente).

### Integrazione

Aggiunge documenti a una pratica già inviata. Può essere:

- **richiesta** dall'Ente;
- **spontanea**, cioè di tua iniziativa, se l'Ente ha attivato la funzione.

---

## Ciclo di vita di un'istanza

### Prima dell'invio

| Stato | Significato | Cosa fare |
|-------|-------------|-----------|
| **In creazione** | L'istanza è nuova e non è stata ancora salvata | Premi **Salva** |
| **In compilazione** | L'istanza è salvata, ma può essere incompleta | Completa i dati e premi **Valida e Salva** |
| **Completata** | I controlli sono superati | Genera il PDF e, se richiesto, firmalo |
| **Firmata** | Hai caricato il PDF firmato | Invia l'istanza |

{: .note }
> Quasi sempre serve la **firma digitale**: procurati una smart card, un token USB o una firma remota.

### Stati di lavorazione dell'Ente

| Stato | Significato | Cosa puoi fare |
|-------|-------------|----------------|
| **Inviata** | L'Ente ha ricevuto l'istanza | Scaricare la ricevuta e aspettare |
| **Protocollata** | L'Ente ha assegnato numero e data di protocollo | Aspettare la registrazione |
| **Registrata** | L'ufficio ha preso in carico la pratica | Inviare comunicazioni e, se previsto, altri documenti |
| **Richiesta integrazioni** | L'Ente ti chiede altri documenti | [Caricarli e inviarli](dettaglio-istanza.html#richiesta-integrazioni-attiva) |
| **Invio integrazioni** | Hai risposto alla richiesta | Aspettare che l'Ente prenda in carico i documenti |

Protocollo e registrazione dipendono dall'Ente, non dal portale. Per sapere i tempi, contatta l'ufficio.

### Stati finali

| Stato | Significato |
|-------|-------------|
| **Esecutiva** | L'Ente ha rilasciato il provvedimento. Puoi ancora inviare comunicazioni, per esempio la fine dei lavori |
| **Archiviata** | La pratica è chiusa, su tua richiesta o per decisione dell'Ente |
| **Diniego** | L'Ente ha dato parere negativo |
| **Revoca delegato** | Il titolare ha revocato l'incarico al professionista |

Con gli ultimi tre stati puoi consultare la pratica, ma non inviare altro.

Per gli stati meno frequenti, vedi [Ciclo di vita dettagliato](appendici/ciclo-vita-dettagliato.html).

### Schema

[![Ciclo di vita di un'istanza GeoTecSUE](../assets/images/ciclo-vita-geotecsue-v2.svg)](../assets/images/ciclo-vita-geotecsue-v2.svg)

Dal telefono, tocca lo schema per aprirlo e ingrandirlo.

---

## Professionista principale

Chi crea l'istanza ne diventa il **professionista principale**. Per l'Ente è il compilatore, il responsabile dell'invio e l'unico referente. Il ruolo passa a un altro solo con una [voltura](gestione-voltura.html).

Il professionista principale può non avere un incarico tecnico nella pratica. In questo caso non inserirlo tra i tecnici incaricati: per l'Ente risulterà solo come compilatore.

## Soggetti compilatori aggiuntivi

Puoi far lavorare altri professionisti su una tua pratica, sia prima sia dopo l'invio. Ci sono due ruoli:

| Operazione | Amministratore | Utente Modifica |
|------------|----------------|-----------------|
| Modificare i dati | Sì | Sì |
| Aggiungere allegati | Sì | Sì |
| Eliminare allegati | Tutti | Solo i propri |
| Pagare con PagoPA | Sì | Sì |
| Creare comunicazioni | Sì | Sì |
| Eliminare un'istanza in compilazione | Sì | No |
| Inviare all'Ente | Sì | No |
| Aggiungere o togliere soggetti | No | No |

Solo il professionista principale può aggiungere o togliere soggetti. I passaggi sono in [Condivisione di un'istanza](condivisione-istanza.html#gestione-soggetti).

{: .note }
> L'Ente non vede i soggetti compilatori. Anche se è un Amministratore a inviare la pratica, all'Ente risulta il professionista principale.

## Pagine utili

- [Interfaccia e convenzioni](interfaccia-e-convenzioni.html)
- [Creazione di una nuova istanza](nuova-istanza.html)
