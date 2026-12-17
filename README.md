# MicPhoto

**MicPhoto** è un editor fotografico leggero che lavora nel browser, pensato per rifinire immagini già sviluppate in RAW e dare loro carattere senza modificare il file originale.

MicPhoto non è un convertitore RAW né sostituisce lo sviluppo in un software dedicato: interviene sulle immagini raster esportate dal flusso di sviluppo.

**Stato:** versione Beta — sorgente di riferimento conservato in questa repository.

## Funzioni

- Regolazioni tonali e interventi locali tramite maschere.
- Maschere radiali e lineari, con strumenti di pennello e gomma.
- Navigazione dell'immagine con zoom e spostamento.
- Livelli e cronologia delle operazioni (undo).
- Esportazione del risultato in JPEG.
- Lavoro non distruttivo: il file originale selezionato non viene sovrascritto.

I formati raster gestiti dal progetto sono JPEG, PNG e WebP. Il funzionamento grafico si basa su WebGL 2 e Canvas.

## Avvio

1. Aprire la pagina dell'applicazione nel browser.
2. Caricare un'immagine JPEG, PNG o WebP.
3. Effettuare le regolazioni e gli interventi locali.
4. Esportare il risultato in JPEG.

È necessario un browser moderno con supporto WebGL 2 e Canvas. Se WebGL 2 è disabilitato o non disponibile, l'applicazione può non avviarsi correttamente.

## File della repository

- `micphoto_betav2.html` — applicazione completa, autonoma e attuale sorgente di riferimento.

Il progetto è distribuito in un singolo file HTML. Non è richiesto un processo di build né l'installazione di pacchetti per consultare il sorgente. Il file contiene un caricamento facoltativo del logo tramite percorso relativo, con fallback integrato.

## Privacy

L'elaborazione delle immagini avviene nel browser dell'utente. La versione sorgente esaminata non contiene servizi di analytics o telemetria né dipendenze JavaScript caricate da CDN. Il caricamento facoltativo del logo non è necessario per usare l'editor.

Prima di utilizzare una copia modificata o ospitata da terzi, verificare sempre il codice e la provenienza della versione.

## Versione pubblica e distribuzione

Questa repository contiene il sorgente e la sua storia Git. La pubblicazione del codice su GitHub **non aggiorna automaticamente** eventuali copie ospitate o distribuite separatamente.

La versione Beta pubblicata su Netlify è disponibile qui: https://micphoto-beta.netlify.app/

Repository: https://github.com/martinitorino-prog/MicPhoto

## Segnalazioni e contributi

Per segnalare problemi o proporre miglioramenti, leggere [CONTRIBUTING.md](CONTRIBUTING.md). Per questioni di sicurezza, seguire [SECURITY.md](SECURITY.md).

## Licenza e diritti

Al momento questa repository non contiene una licenza open source. La visibilità pubblica del codice non equivale a un'autorizzazione generale a riutilizzarlo, distribuirlo o pubblicarne versioni derivate. Consultare il titolare dei diritti prima di qualsiasi riutilizzo. La licenza potrà essere aggiunta con una decisione esplicita del titolare.
