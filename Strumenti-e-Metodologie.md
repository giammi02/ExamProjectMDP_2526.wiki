# 📚 Strumenti e Metodologie

Il progetto è stato sviluppato utilizzando strumenti scelti in base ai requisiti della consegna e alle necessità emerse durante lo sviluppo.

## Tecnologie utilizzate

| Strumento | Versione | Utilizzo |
|---|---:|---|
| Java | 25 | Linguaggio del progetto |
| Gradle | 9.4.1 | Build, gestione delle dipendenze, test ed esecuzione |
| JavaFX | 26.0.1 | Realizzazione dell'interfaccia grafica |
| Gson | 2.14.0 | Serializzazione e deserializzazione dei file JSON |
| Guava | 33.5.0-jre | Utilizzo di `BiMap` per associare entità e posizioni |
| Git | — | Controllo di versione e gestione dei branch |
| GitHub | — | Repository pubblico, README e Wiki |

Sono stati inoltre utilizzati:

* IntelliJ IDEA come ambiente di sviluppo;
* Scene Builder per la costruzione della struttura FXML;
* CSS per lo stile dell'interfaccia;
* JSON per configurazioni e salvataggio.

## Gradle

Il repository include il Gradle Wrapper, permettendo di utilizzare la versione prevista di Gradle senza richiedere un'installazione globale.

JavaFX e le altre librerie vengono scaricate automaticamente come dipendenze Gradle.

Il file `gradlew` è versionato con il permesso di esecuzione, permettendo l'utilizzo dei comandi anche su Linux e macOS. Il progetto è stato compilato ed eseguito sia su Windows sia su Linux.

## Sviluppo incrementale

Lo sviluppo è avvenuto in modo incrementale.

Le principali fasi sono state:

1. modellazione di griglia, entità e movimento;
2. realizzazione di interazioni e dialoghi;
3. aggiunta di inventario e oggetti;
4. introduzione di mondi multipli e portali;
5. caricamento delle configurazioni JSON;
6. bootstrap e ripristino della partita;
7. implementazione della persistenza;
8. introduzione di engine e controller;
9. integrazione con JavaFX;
10. refactoring e correzione dei problemi emersi.

## Progettazione orientata alle responsabilità

Durante lo sviluppo è stata data particolare attenzione alla responsabilità di ogni componente.

Alcune delle principali decisioni sono state:

* la posizione appartiene alla mappa, non all'entità;
* il movimento viene deciso da `MovementSystem`;
* la selezione delle interazioni è decisa da `InteractionSystem`;
* il salvataggio viene coordinato da `GameSaveService`;
* la conversione dei dati appartiene ai mapper;
* l'accesso ai file appartiene ai repository e ai loader;
* la rappresentazione grafica appartiene alla view;
* la scelta delle implementazioni concrete appartiene al composition root.

Queste decisioni sono state riviste durante lo sviluppo quando nuove funzionalità rendevano evidenti responsabilità o dipendenze poco chiare.

## Dependency injection

Le principali dipendenze vengono fornite tramite costruttore.

`StandardGameEngine`, ad esempio, riceve i sistemi che deve coordinare invece di costruirli direttamente.

La composizione avviene nella classe `JavaFxGameApplicationFactory`.

## Approccio data-driven

Il progetto utilizza un approccio parzialmente data-driven.

Sono descritti tramite JSON:

* mondi;
* spawn;
* player;
* NPC;
* portali;
* dialoghi;
* oggetti.

Le regole rimangono invece implementate in Java attraverso sistemi, condizioni ed effetti.

Questa scelta permette di separare i contenuti dal comportamento senza introdurre un linguaggio di scripting dedicato.

## Git e workflow

Git è stato utilizzato durante tutto lo sviluppo con commit dedicati a funzionalità, correzioni, refactoring, documentazione e configurazione del build.

I messaggi seguono generalmente una convenzione simile a Conventional Commits:

```text
feat: ...
fix: ...
refactor: ...
docs: ...
build: ...
```

È stato utilizzato un workflow ispirato al trunk-based development, come introdotto a lezione:

* `main` come branch principale di integrazione;
* branch di breve durata per modifiche circoscritte;
* integrazione frequente;
* merge mantenuti visibili nella storia Git;
* commit piccoli, delimitati a una modifica riconoscibile.

## Stile del codice

Nel progetto sono stati utilizzati:

* interfacce per contratti e capability;
* classi astratte per stato e codice condiviso;
* record per value object e DTO;
* enum per insiemi chiusi;
* collezioni immutabili quando possibile;
* `Optional` per rappresentare assenze previste;
* Javadoc per i principali contratti;
* metodi privati per separare i passaggi interni.

L'obiettivo è stato mantenere il codice leggibile (principio "code as prose") e rendere riconoscibili le responsabilità dei diversi componenti.

## Supporto AI

Gemini e ChatGPT sono stati utilizzati come strumenti di supporto allo studio, alla progettazione, alla revisione, al debugging e alla documentazione.

L'utilizzo completo è descritto nella sezione [Uso dell'AI](Uso-dell-AI).