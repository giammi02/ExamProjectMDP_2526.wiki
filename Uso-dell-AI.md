# 🤖 Uso dell'AI

Durante lo sviluppo sono stati utilizzati **Gemini** e **ChatGPT** come strumenti di supporto allo studio, alla progettazione e alla revisione.

L'AI non è stata utilizzata per generare autonomamente codice, ma come strumento di confronto e revisione.

## Supporto teorico

Gli strumenti sono stati utilizzati per comprendere o approfondire concetti come:

* principi SOLID;
* separazione delle responsabilità;
* pattern MVC;
* dependency injection;
* factory, mapper, repository e registry;
* serializzazione e DTO;
* funzionamento di JavaFX, FXML e `Canvas`;
* propagazione degli eventi JavaFX;
* uso di `BiMap` della libreria Guava;
* configurazione di Gradle;
* comandi e workflow Git.

Le risposte sono state utilizzate come punto di partenza per comprendere i concetti.

## Discussione delle scelte progettuali

Una parte importante dell'utilizzo ha riguardato il confronto tra possibili soluzioni architetturali.

Tra le questioni analizzate:

* distinzione tra `ResourceId` e `InstanceId`;
* confine tra configurazioni statiche e oggetti runtime;
* opportunità di introdurre definition separate dai DTO;
* divisione tra config DTO e save DTO;
* responsabilità della posizione delle entità;
* organizzazione di mapper, builder e bootstrapper;
* ruolo e collocazione dei registry;
* composizione delle interazioni tramite Java o JSON;
* separazione tra `GameEngine`, controller e view;
* individuazione delle interfacce realmente necessarie.

Le proposte non sono state accettate automaticamente. Alcune soluzioni, come una gerarchia completa di definition o la serializzazione totale delle interazioni, sono state scartate perché considerate troppo complesse per le necessità del progetto.

## Revisione e debugging

L'AI è stata utilizzata per analizzare errori e comportamenti inattesi, tra cui:

* errori nell'utilizzo degli stream;
* type erasure negli overload generici;
* dipendenze eccessive tra classi;
* costruzione e ripristino dei mondi;
* risoluzione runtime degli speaker (dialoghi);
* caricamento delle risorse;
* permessi del Gradle Wrapper su Linux;
* organizzazione dei package;
* coerenza tra Javadoc e implementazioni.

Le indicazioni ricevute sono state verificate attraverso compilatore, IDE, build Gradle ed esecuzione manuale del gioco.

## Documentazione e Git

Gli strumenti sono stati utilizzati anche per:

* revisionare alcuni Javadoc;
* chiarire i contratti dei metodi;
* migliorare i messaggi di commit;
* comprendere comandi Git;
* supportare merge e risoluzione dei conflitti;
* organizzare e formattare in Markdown README e Wiki;
* verificare la coerenza tra documentazione e codice.

## Strumenti non utilizzati

Non sono stati utilizzati:

* autocompletamento AI integrato nell'IDE;
* generazione automatica per la scrittura del codice;
* strumenti autorizzati a effettuare autonomamente commit o pubblicazioni.

## Processo di verifica

Le proposte rilevanti sono state controllate attraverso uno o più dei seguenti passaggi:

1. lettura e comprensione del codice;
2. confronto con le responsabilità delle classi;
3. compilazione tramite Gradle;
4. esecuzione manuale del gioco;
5. verifica dei principali flussi applicativi;
6. test su Windows e Linux (con VirtualBox);
7. modifica o rifiuto delle soluzioni non coerenti.

Per cui l'AI è stata trattata come uno strumento di supporto e confronto, non come una fonte automaticamente corretta.