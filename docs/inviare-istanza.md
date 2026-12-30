---
title: Inviare un'istanza
nav_order: 22
parent: Le mie istanze
description: Come generare il PDF, firmarlo digitalmente e inviare all'Ente una pratica, una comunicazione o un'integrazione su GeoTecSUE
keywords: [inviare istanza, trasmettere istanza, generare PDF, firma digitale, CAdES, p7m, completata, firmata, invio, ricevuta, integrazioni, documenti liberi]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Inviare un'istanza

Questa pagina spiega come spedire all'Ente una pratica [compilata](compilare-istanza.html) e validata.

## In breve

1. Controlla che la pratica sia **Completata**.
2. Premi **Genera** per creare il PDF.
3. Scarica il PDF e firmalo digitalmente.
4. Carica il file firmato.
5. Premi **Invia**.

Tutto si fa da **Le mie istanze**, **Elenco istanze**, nella riga della pratica.

![Elenco delle pratiche in compilazione: PDF, file firmato, pulsanti Genera, Carica e Invia](../assets/images/istanze/in-compilazione.png)

{: .note }
> I pulsanti per l'invio compaiono solo se la pratica è **Completata** o **Firmata**. Se è **In compilazione**, aprila e premi [Valida e Salva](compilare-istanza.html#valida-e-salva-pulsante-verde-con-dischetto-e-spunta).

---

## Inviare una pratica {#invio-pratica}

### 1. Generare il PDF

Premi **Genera** e aspetta il messaggio "PDF generato con successo". Nella riga compare l'icona del **PDF**.

### 2. Scaricare e rileggere il PDF

Premi l'icona del **PDF** e controlla il documento: è quello che l'Ente riceverà. Se trovi un errore, correggi la pratica, premi di nuovo **Valida e Salva** e rigenera il PDF.

### 3. Firmare il PDF

Firma il file con il tuo software, in formato **CAdES**. Ottieni un file che di solito termina con `.pdf.p7m`.

{: .warning }
> Firma **il PDF appena scaricato**, senza modificarlo. Non aprirlo e salvarlo di nuovo, non stamparlo in PDF e non unirlo ad altri file: il portale controlla che il contenuto firmato sia identico a quello generato.

### 4. Caricare il file firmato

1. Nella colonna **P7M** scegli il file, oppure trascinalo sul campo.
2. Premi il pulsante con la **freccia verso l'alto**.

Se il file è corretto, la pratica passa allo stato **Firmata**.

### 5. Inviare

Premi **Invia** e conferma. Quando appare il messaggio "inviata con successo", la pratica passa allo stato **Inviata** e si sposta nell'elenco delle **pratiche inviate**.

{: .note }
> Se **Invia** compare già dopo aver generato il PDF, per quella pratica l'Ente non richiede la firma: puoi saltare i passi 3 e 4.

### Dopo l'invio

- La pratica non si può più modificare.
- Dopo qualche istante trovi la **ricevuta di invio** nell'elenco e nel [dettaglio della pratica](dettaglio-istanza.html#ricevute).
- L'Ente deve protocollare e registrare la pratica prima che tu possa inviare comunicazioni.

---

## Inviare una comunicazione

Le comunicazioni, come l'inizio o la fine dei lavori, si inviano dal [dettaglio della pratica](dettaglio-istanza.html#comunicazioni-verso-lente), nella sezione **Comunicazioni verso l'Ente**. I passi sono gli stessi: genera il PDF, firmalo se richiesto, caricalo e premi **Invia**.

## Rispondere a una richiesta di integrazioni

Se l'Ente chiede altri documenti, caricali nel [dettaglio della pratica](dettaglio-istanza.html#richiesta-integrazioni-attiva) e premi **Invia Documenti Integrativi**. Non serve generare il PDF.

## Inviare altri documenti di tua iniziativa

Se l'Ente lo consente, nel dettaglio trovi la sezione [Invio documentazione all'Ente](dettaglio-istanza.html#invio-documentazione). Anche qui non serve generare il PDF.

---

## Se qualcosa non funziona

### Il pulsante Invia non appare

| Causa | Cosa fare |
|-------|-----------|
| La pratica è **In compilazione** | Aprila e premi **Valida e Salva** |
| Il PDF non è stato generato | Premi **Genera** |
| Manca il file firmato | Caricalo nella colonna **P7M** |
| In alto c'è l'avviso sul profilo incompleto | Completa il [tuo profilo](accesso-e-profilo.html#modificare-i-dati-del-profilo) |

Se il pulsante c'è ma è **spento**, il tuo ruolo è **Utente Modifica**: l'invio spetta al professionista principale o a un amministratore.

### "Il file firmato digitalmente non corrisponde all'originale"

Il file caricato non contiene l'ultimo PDF generato. Succede se hai firmato una copia vecchia, un file modificato o il PDF di un'altra pratica.

1. Premi di nuovo **Genera**.
2. Scarica il nuovo PDF. Se nella cartella ci sono copie precedenti, eliminale per non confonderle.
3. Firma quel file, senza modificarlo.
4. Caricalo di nuovo.

{: .note }
> Se rigeneri il PDF, anche la firma va rifatta: il file firmato in precedenza non è più valido.

### La firma non viene accettata

- Usa il formato **CAdES** (`.p7m`).
- Controlla che il certificato non sia scaduto.
- Aggiorna il software di firma.

### Non trovi il PDF scaricato

Di solito è nella cartella **Download**. Se non c'è, controlla nelle impostazioni del browser dove vengono salvati i file e scaricalo di nuovo.
