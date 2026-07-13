Il progetto parte dal pattern MVC presentato durante il corso, ma introduce alcuni layer aggiuntivi per separare la logica di gioco dalla costruzione iniziale degli oggetti e dai dettagli tecnici di persistenza.

## Struttura generale

```text
it.unicam.cs.mpgc.rpg122636
├── model
│   ├── dialogues
│   ├── entities
│   ├── interactions
│   ├── inventory
│   ├── items
│   ├── story
│   └── world
├── application
│   ├── engine
│   └── save
├── controller
├── view
├── bootstrap
│   ├── config
│   ├── interactions
│   └── mapper
├── infrastructure
│   ├── common
│   ├── content
│   └── persistence
├── configuration
└── utils

```

## Model
Il package `model` contiene la rappresentazione e le regole principali del gioco:
* entità e relative capacità;
* mondi, griglie e posizioni;
* movimento;
* interazioni, condizioni ed effetti;
* dialoghi;
* inventario e oggetti;
* avanzamento della storia.

`GameContext` raccoglie i principali elementi che compongono lo stato della sessione (stato runtime): player, generatore degli identificatori e state managers.
Il model non dipende da JavaFX o Gson.

## Controller

* `GameController`, implementato da `StandardGameController`, espone alla GUI i comandi disponibili. L'implementazione coordina `GameEngine` e `GameSaveService`, delegando loro rispettivamente le operazioni di gameplay e il salvataggio. Mantiene inoltre il semplice stato di visibilità dell'inventario. **Non dipende da JavaFX** e costituisce una facciata tra l'interfaccia grafica e il layer applicativo.
* `GameViewController` è il controller specifico di JavaFX. Riceve tramite FXML i componenti della schermata, traduce gli input da tastiera e il pulsante di salvataggio in chiamate a `GameController` richiamando poi l'aggiornamento della view. 

## View

Il package `view` contiene i componenti responsabili della rappresentazione grafica dello stato del gioco tramite JavaFX:
* GameRenderer coordina il rendering complessivo;
* MapRenderer disegna mappa ed entità sul Canvas;
* InventoryRenderer rappresenta gli l'inventario;
* DialogueView aggiorna e controlla il pannello dei dialoghi;
* SpriteCatalog carica e mantiene in cache gli sprite.

## Application 

Il layer `application` coordina le operazioni ad alto livello. `GameEngine` espone i casi d'uso del gameplay, come movimento, interazione e avanzamento dei dialoghi. La sua implementazione delega le regole specifiche a MovementSystem, InteractionSystem e DialogueLineResolver.
Il modulo `application.save` coordina invece il salvataggio.

## Bootstrap

Il package `bootstrap` costruisce lo stato iniziale della partita.
Il processo può seguire due percorsi:

* Configurazioni JSON ──→ nuova partita ──→ GameContext
* Salvataggio JSON + configurazioni JSON   ──→ ripristino partita ──→ GameContext
                              ↓
                         

L'implementazione `StandardGameBootstrapper` verifica la presenza di un salvataggio e decide quale percorso utilizzare.

L'implementazione `StandardWorldsBuilder` costruisce prima le istanze vuote dei mondi e successivamente le popola. Questo ordine di costruzione è necessario per i portali, le cui interazioni associate necessitano delle istanze dei mondi (mondo sorgente e mondo di destinazione) per poter funzionare.
I mapper trasformano DTO di configurazione e DTO di salvataggio (quest'ultimi contenuti ed elaborati in `application.save`) in oggetti del dominio.

## Infrastructure 

Il package `infrastructure` contiene i dettagli tecnici legati a Gson.
Le implementazioni principali sono:

`GsonLoader` e `GsonFileManager`, che raccolgono le operazioni comuni su JSON e file.
`GsonGameConfigLoader`, che carica le configurazioni;
`GsonGameSaveRepository`, che legge e scrive il salvataggio;
Le classi del dominio non conoscono queste implementazioni. I layer superiori dipendono da contratti come `GameConfigLoader` e `GameSaveRepository`.

## Configuration

`JavaFxGameApplicationFactory` è la composition root dell'applicazione: crea le implementazioni concrete, collega le dipendenze e carica il file FXML.
È l'unico punto che conosce contemporaneamente bootstrap, infrastructure, application, controller e JavaFX.


