---
title: Troubleshooting
nav_order: 20
parent: Assistenza, risoluzione problemi e FAQ
description: I problemi più comuni su GeoTecSUE e come risolverli - comunicazioni mancanti, allegati, pagamenti, validazione, accesso e protocollo
keywords: [troubleshooting, problemi comuni, errori, soluzioni, risoluzione problemi, FAQ tecnica, comunicazioni mancanti, IUV, allegati, presa visione, rilevatore, CAP]
IDRegione: 99
IDTipoPratica: 9999
Fonte: Manuale
---

# Problemi comuni (troubleshooting)

Qui trovi i problemi segnalati più spesso all'assistenza negli ultimi tre anni, a partire dal più frequente.

| Problema | Vai a |
|----------|-------|
| Non trovo inizio lavori, fine lavori o altre comunicazioni | [Comunicazioni](#1-comunicazioni-mancanti-menu-scomparso) |
| Un allegato non viene accettato o risulta mancante | [Allegati](#2-caricamento-file-e-allegati) |
| La pratica non supera i controlli | [Validazione](#validazione) |
| Non riesco a creare lo IUV o il pagamento non risulta | [Pagamenti](#3-pagamenti-pagopa-e-iuv) |
| Devo presentare una variante o una pratica collegata | [Varianti](#varianti) |
| Ho inviato una pratica per errore | [Annullare una pratica](#annullare) |
| La pratica non è ancora protocollata o registrata | [Protocollo e ricevute](#protocollo) |
| Non riesco ad accedere o non vedo le mie pratiche | [Accesso](#accesso) |
| Il portale è lento o dà errore | [Problemi tecnici](#problemi-tecnici-del-sistema) |

---

## Comunicazioni mancanti
{: id="1-comunicazioni-mancanti-menu-scomparso"}

### Non trovo la comunicazione che devo inviare

1. Controlla lo stato: la pratica deve essere almeno **Registrata**. Se è **Protocollata**, vedi [Protocollo e ricevute](#protocollo).
2. Se lo è, l'Ente **non ha attivato** quella comunicazione per il tuo tipo di pratica. Capita spesso, per esempio, con le CILAS e le denunce sismiche.
3. Contatta l'Ente e indica il numero della pratica, il tipo e la comunicazione che ti serve.
4. Quando l'Ente l'ha attivata, ricarica la pagina.

L'attivazione richiede pochi minuti. Se l'Ente non sa come fare, può chiedere supporto a SISCOM.

### Avevo iniziato una comunicazione e ora non c'è più

Alcuni Enti nascondono le comunicazioni quando chiedono integrazioni. **Non hai perso nulla**: rispondi alla richiesta e, quando l'Ente l'avrà acquisita, la comunicazione tornerà visibile.

---

## Allegati
{: id="2-caricamento-file-e-allegati"}

### Ho caricato il file, ma il portale dice che manca

Probabilmente è finito tra i **documenti liberi** invece che tra quelli **obbligatori**.

1. Apri il quadro riepilogativo della documentazione.
2. Elimina il file dai documenti liberi.
3. Caricalo nella **riga del documento richiesto**.

Se il file è già nella riga giusta, il problema può essere un altro: premi **Valida e Salva** e leggi il messaggio.

### Il file è firmato, ma il portale dice che non lo è

Il portale accetta la firma in formato **CAdES**. Controlla il nome del file: deve finire con `.pdf.p7m`.

| Nome del file | Risultato |
|---------------|-----------|
| `relazione.pdf.p7m` | Corretto |
| `relazione.pdf` | Non è firmato in CAdES |
| `relazione.p7m` | Manca `.pdf` |
| `relazione.pdf - Copia.p7m` | È una copia rinominata dal computer |

Firma di nuovo il documento originale e carica il file ottenuto, senza cambiargli nome.

### Il file è troppo grande

Il limite dipende dall'Ente. Puoi:

- salvare di nuovo il PDF con una qualità più bassa, per esempio 150-200 DPI per le immagini;
- dividere il documento in più file, se quella riga ne accetta più di uno.

{: .warning }
> Se il documento è firmato, riduci il file **prima** di firmarlo: ogni modifica annulla la firma. Evita i siti che comprimono i PDF online, se il documento contiene dati personali.

### Il formato non è accettato

Controlla nella riga del documento quali formati accetta l'Ente e se serve la firma digitale.

---

## Validazione {#validazione}

### Appare un errore e non capisco quale campo manca

Quando premi **Valida e Salva**, il portale mostra il messaggio e ti porta **nel punto da correggere**: guarda lì, anche se più in basso vedi altre parti in rosso. Dopo ogni correzione ripeti la validazione, perché gli errori vengono segnalati uno alla volta.

Per la spiegazione dei messaggi, vedi [Errori di validazione](errori-validazione.html).

### Mi chiede i dati di una ditta {#dati-ditta}

Nella sezione della ditta, società o ente l'elenco **In qualità di** non è vuoto.

- **Se il titolare è un privato**, scegli la **voce vuota**: gli altri campi non saranno più obbligatori. Non scegliere "Titolare", che significa titolare di una ditta.
- **Se la ditta c'è**, compila tutti i campi gialli. Come telefono fisso puoi ripetere il cellulare. Se la ditta non ha un codice fiscale diverso, ripeti la Partita IVA.

### "Selezionare la presa visione per il rilascio del permesso" {#presa-visione}

Il messaggio riguarda la sezione **Sanatoria**. Sotto la voce che hai scelto ci sono una o due caselle da spuntare. Iniziano così:

- "il rilascio del permesso di costruire in sanatoria è subordinato al pagamento...";
- "lo Sportello Unico può subordinare il rilascio del permesso di costruire in sanatoria...".

Spunta **tutte** quelle presenti: di solito manca la seconda.

### "Non è stato selezionato nessun Tecnico come Rilevatore" {#rilevatore}

Nelle sanatorie serve un tecnico rilevatore.

1. Vai in **Soggetti coinvolti**, **Tecnici incaricati**.
2. Apri il tecnico con la **matita**, oppure premi **Aggiungi**.
3. Spunta il ruolo di **rilevatore** e premi **Salva** nel riquadro.

La stessa persona può avere più ruoli.

### "Non è stata selezionata nessuna voce per 'Tecnici incaricati'"

Aggiungere i tecnici non basta. Nella sezione **Tecnici incaricati** delle dichiarazioni scegli anche la voce che dice che li hai incaricati.

### Ho scritto i mappali, ma risultano mancanti

Conferma ogni riga con il pulsante verde con la **spunta**, poi premi **Salva**. Vedi [Dati catastali](compilare-istanza.html#dati-catastali).

### "Non è stata selezionata alcuna voce per documentazione imprese esecutrici"

Nella sezione sulla salute e sicurezza nei luoghi di lavoro hai indicato che l'intervento ricade nelle norme, ma manca la scelta successiva. Indica se il cantiere è **inferiore** oppure **pari o superiore** a 200 uomini-giorno.

---

## Pagamenti PagoPA e IUV
{: id="3-pagamenti-pagopa-e-iuv"}

### Non riesco a creare lo IUV

La causa più frequente è il **CAP** del titolare. Il portale può indicare che il formato non è corretto.

1. Controlla che il CAP abbia **5 cifre**. Se il titolare vive all'estero, scrivi **00000**.
2. Controlla anche codice fiscale, e-mail e indirizzo. Nel campo del codice fiscale non scrivere una Partita IVA, se chi paga è una persona.
3. Premi **Salva** e riprova.

Se non funziona, scrivi all'[assistenza tecnica](assistenza-tecnica.html) indicando il numero della pratica.

### Non riesco a stampare l'avviso di pagamento

Di solito è un'interruzione temporanea del servizio di pagamento dell'Ente. Riprova dopo qualche ora. Lo IUV già creato resta valido.

### Ho pagato, ma il pagamento non risulta

1. Aspetta 10-15 minuti.
2. Aggiorna lo stato del pagamento con il pulsante accanto allo IUV.
3. Se non cambia, controlla di aver pagato proprio quel codice e riprova dopo 24 ore.
4. Se ancora non risulta, contatta **l'Ente** con la ricevuta del pagamento.

### Lo IUV è scaduto

Un codice scaduto non si può pagare. Durante la compilazione, eliminalo con il **cestino** e creane uno nuovo. Se hai già inviato la pratica il cestino non c'è: chiedi all'Ente di sostituire il codice.

### Ho pagato fuori dal portale {#pagato-fuori}

Se hai pagato con PagoPA dal sito dell'Ente, prova a collegare il pagamento:

1. Premi **Ho già uno IUV**.
2. Inserisci lo **IUV**, di solito 17 cifre, e non il codice avviso, che ne ha 18 e inizia con 3.

Il portale lo accetta solo se il tipo di pagamento è lo stesso previsto per la pratica. Se lo rifiuta, o se hai pagato con un bonifico, contatta **l'Ente**: può sbloccare la pratica o chiederci di associare il pagamento.

Il significato degli stati è in [Stati PagoPA](appendici/pagopa-stati.html).

---

## Varianti e pratiche collegate {#varianti}

### Come presento una variante?

La variante è una **pratica nuova**: non si crea dentro quella originale.

1. [Crea una nuova istanza](nuova-istanza.html) del tipo corretto.
2. Se il modello lo prevede, indica numero e data della pratica che stai variando.
3. Scrivilo anche nella descrizione, per esempio: "Variante alla SCIA n. ... del ...".

Se hai dubbi su quale pratica presentare, chiedi all'Ufficio Tecnico.

### Come collego una denuncia sismica a una SCIA?

Presenta la denuncia sismica come pratica separata e indica nella descrizione il numero della SCIA. Il collegamento lo fa l'Ente.

---

## Annullare una pratica inviata {#annullare}

Una pratica inviata non si può cancellare. Quando è **Registrata** puoi [chiedere l'archiviazione](dettaglio-istanza.html#richiedere-larchiviazione). Decide l'Ente.

Se hai chiesto l'archiviazione per errore, contatta l'Ente: può riportare la pratica allo stato precedente.

---

## Protocollo e ricevute {#protocollo}

### La pratica è ancora "Inviata"

L'invio è riuscito. Il protocollo lo assegna **l'Ente**, di solito in poche ore o pochi giorni. Per sapere i tempi, contatta l'ufficio.

### La pratica è "Protocollata" e non posso inviare nulla

Comunicazioni e integrazioni si possono inviare solo dopo la **registrazione**, che spetta all'Ente. Se passa molto tempo, contatta l'ufficio e indica numero e protocollo della pratica. Se l'ufficio risponde che la pratica è già registrata, può chiedere supporto a SISCOM.

### La ricevuta non riporta numero e data di protocollo

Apri il dettaglio della pratica, vai a [Ricevute](dettaglio-istanza.html#ricevute) e generala di nuovo. Se i dati mancano ancora, scrivi all'[assistenza tecnica](assistenza-tecnica.html).

---

## Accesso {#accesso}

### Prima usavo nome utente e password

Dal 28 febbraio 2021 le Pubbliche Amministrazioni devono usare SPID o CIE. Non è una scelta del portale. Vedi [Accesso e profilo](accesso-e-profilo.html).

### Ho effettuato l'accesso, ma non vedo le mie pratiche

Forse le hai create con un account collegato alla Partita IVA, che è separato da quello di SPID e CIE. Vedi [Spostare le pratiche](faq.html#spostare-pratiche) nelle FAQ.

---

## Problemi tecnici {#problemi-tecnici-del-sistema}

### Il portale è lento o mostra un errore

1. Ricarica la pagina con **Ctrl + F5** (**Cmd + Maiusc + R** su Mac).
2. Aspetta qualche minuto e riprova.
3. Prova con un altro browser.
4. Se dopo 30 minuti il problema resta, scrivi all'[assistenza tecnica](assistenza-tecnica.html) e indica l'ora precisa.

### Quale browser usare

Vanno bene le versioni aggiornate di **Chrome, Edge, Firefox e Safari**. Internet Explorer non funziona.

Puoi usare il portale anche da telefono e tablet. Per compilare una pratica e firmare i documenti è più comodo il computer.

### Ho perso i dati che avevo scritto

Apri di nuovo la pratica: vedrai i dati dell'ultimo salvataggio. Quelli scritti dopo non si possono recuperare. Premi spesso **Salva** e aspetta la conferma prima di chiudere la pagina.
