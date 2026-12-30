---
title: Ciclo di vita dettagliato
parent: Appendici
nav_order: 1
description: Descrizione completa di tutti gli stati possibili durante il ciclo di vita di un'istanza su GeoTecSUE, inclusi stati regionali e deprecati
keywords: [stati pratica, ciclo di vita, inviata, protocollata, registrata, esecutiva, archiviata, diniego, integrazioni, verificata, rifiutata]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Ciclo di vita dettagliato

Qui trovi tutti gli stati di una pratica, anche quelli meno comuni. Per i principali basta la tabella nelle [Nozioni di base](../nozioni-di-base.html#ciclo-di-vita-di-unistanza).

## Cosa puoi fare in ogni stato

| Stato | Modificare | Inviare comunicazioni | Chi deve agire |
|-------|------------|-----------------------|----------------|
| [In Creazione](#in-creazione) | Sì | No | Tu |
| [In Compilazione](#in-compilazione) | Sì | No | Tu |
| [Completata](#completata) | Sì | No | Tu |
| [Firmata](#firmata) | Sì | No | Tu |
| [Inviata](#inviata) | No | No | Ente |
| [Protocollata](#protocollata) | No | No | Ente |
| [Registrata](#registrata) | No | Sì | Ente |
| [Richiesta Integrazioni](#richiesta-integrazioni) | No | Dipende dall'Ente | Tu |
| [Invio Integrazioni](#invio-integrazioni) | No | No | Ente |
| [Richiesta Archiviazione](#richiesta-archiviazione) | No | No | Ente |
| [Esecutiva](#esecutiva) | No | Sì | Nessuno |
| [Archiviata](#archiviata) | No | No | Nessuno |
| [Diniego](#diniego) | No | No | Nessuno |
| [Revoca Delegato](#revoca-delegato) | No | No | Titolare ed Ente |

---

## Prima dell'invio

### In Creazione

L'istanza è nuova e non è mai stata salvata. Premi **Salva** per non perderla.

### In Compilazione

L'istanza è salvata, ma può essere incompleta. Puoi riprenderla quando vuoi: non c'è una scadenza. Puoi anche farci lavorare un [collega](../condivisione-istanza.html#gestione-soggetti) o eliminarla.

Quando è pronta, premi **Valida e Salva**.

### Completata

I controlli sono superati: dati, allegati e pagamenti obbligatori ci sono tutti. Genera il PDF e, se l'Ente lo richiede, firmalo.

Se modifichi e salvi la pratica, torna **In Compilazione**.

### Firmata

Hai caricato il PDF firmato. Premi **Invia**. I passaggi sono in [Inviare un'istanza](../inviare-istanza.html).

---

## Lavorazione dell'Ente

### Inviata

L'Ente ha ricevuto la pratica e deve assegnare il protocollo. Trovi la **ricevuta di invio** nel dettaglio.

Se il protocollo è automatico bastano pochi minuti, altrimenti possono servire alcuni giorni.

### Protocollata

L'Ente ha assegnato **numero e data di protocollo**. Trovi la **ricevuta di protocollazione**.

Per inviare comunicazioni o altri documenti devi aspettare la registrazione.

### Registrata

L'ufficio ha preso in carico la pratica e le ha dato un **numero di registrazione**. Trovi la relativa ricevuta e, se indicati, i nomi dei responsabili.

Da ora puoi inviare [comunicazioni](../dettaglio-istanza.html#comunicazioni-verso-lente) e, se l'Ente lo permette, [altri documenti](../dettaglio-istanza.html#invio-documentazione).

---

## Integrazioni e richiesta di archiviazione

### Richiesta Integrazioni

L'Ente ti chiede altri documenti. [Caricali e inviali](../dettaglio-istanza.html#richiesta-integrazioni-attiva) entro il termine indicato nella richiesta.

In questo stato alcuni Enti bloccano le comunicazioni. Quelle che stavi compilando non vanno perse.

### Invio Integrazioni

Hai risposto alla richiesta. Quando l'Ente accetta i documenti, la pratica torna nello stato in cui era prima, di solito **Registrata**.

### Richiesta Archiviazione

Hai chiesto di [chiudere la pratica](../dettaglio-istanza.html#richiedere-larchiviazione), per esempio perché i lavori non si faranno. L'archiviazione non è automatica: decide l'Ente.

---

## Stati finali

### Esecutiva

L'Ente ha rilasciato il **provvedimento**, per esempio il Permesso di Costruire. Lo trovi in [Dati Ente](../dettaglio-istanza.html#dati-ente).

Puoi ancora inviare comunicazioni, come l'inizio e la fine dei lavori.

### Archiviata

La pratica è chiusa, su tua richiesta o per decisione dell'Ente. Per esempio perché è stata presentata per errore, o allo sportello sbagliato, o perché mancavano i documenti richiesti.

Puoi consultarla e scaricare i documenti. Se è stata archiviata per errore, contatta l'Ente: è l'unico che può annullare l'archiviazione. Altrimenti, per ripresentarla serve una nuova istanza.

### Diniego

L'Ente ha dato parere negativo. In [Dati Ente](../dettaglio-istanza.html#dati-ente) trovi il provvedimento e i motivi.

Per ripresentare la pratica, risolvi i motivi del diniego e crea una nuova istanza.

### Revoca Delegato

Il titolare ha revocato l'incarico al professionista e non c'è accordo per una [voltura](../gestione-voltura.html#voltura-professionista). Il professionista può consultare la pratica, ma non lavorarci.

Per chiarire la situazione, contatta il titolare e l'Ente.

---

## Notifica preliminare in Piemonte {#stati-regionali-specifici-piemonte}

Questi due stati riguardano solo la [Notifica Preliminare](../notifica-preliminare.html).

### Inviata SPRESALWEB (via MUDE)

La notifica è stata trasmessa al sistema regionale MUDE, che la inoltra all'ASL. Trovi la **ricevuta di invio**.

### Protocollata SPRESALWEB

L'ASL ha protocollato la notifica, di solito dopo poche ore. Trovi la **ricevuta di protocollazione**. L'iter è concluso.

---

## Stati poco usati {#stati-non-utilizzati-o-deprecati}

### Rifiutata

L'Ente ha respinto la pratica prima di protocollarla. Succede di rado, perché di solito gli Enti protocollano e poi archiviano. Contatta l'ufficio per conoscere il motivo.

### Verificata

L'Ente ha segnato come controllata una pratica che non prevede un provvedimento, per esempio una SCIA o una CILA. È un'informazione interna, che spesso l'Ente non trasmette al portale. Per te non cambia nulla.
