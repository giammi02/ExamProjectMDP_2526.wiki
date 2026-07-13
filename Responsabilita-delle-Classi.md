Le classi sono organizzate per area funzionale. Le classi di dominio rappresentano stato e regole del gioco; controller, mapper e servizi coordinano invece operazioni esterne al dominio.

## Avvio e configurazione

| Classe | Responsabilità |
|---|---|
| `App` | Avvia JavaFX, crea la `Scene`, collega gli eventi da tastiera e mostra lo `Stage` |
| `JavaFxGameApplicationFactory` | Costruisce e collega tutte le dipendenze concrete dell'applicazione. È la composition root |
| `GameApplication` | Trasporta il nodo radice della GUI e il relativo controller, `GameViewController` già inizializzati |

`App` non costruisce manualmente engine, repository o renderer. Questa responsabilità è concentrata nella factory, mantenendo il punto di ingresso breve.

## Stato e logica applicativa

| Classe | Responsabilità |
|---|---|
| `GameContext` | Rappruppa i principali oggetti che compongono lo stato della sessione di gioco |
| `StandardGameEngine` | Coordina movimento, interazioni e dialoghi attraverso i rispettivi sistemi |
| `StandardGameController` | Espone i comandi del gioco delegandone l'esecuzione ai servizi applicativi |
| `StandardGameSaveService` | Coordina conversione e scrittura del salvataggio |
| `StandardGameSaveMapper` | Trasforma lo stato di dominio in DTO di salvataggio |

## Entità

| Classe | Responsabilità |
|---|---|
| `AbstractEntity` | Conserva `InstanceId` e `ResourceId`, comuni a tutte le entità |
| `AbstractCharacter` | Aggiunge nome e orientamento alle entità che rappresentano personaggi |
| `Player` | Rappresenta il personaggio controllato dall'utente |
| `NPC` | Rappresenta un personaggio non giocante interagibile |
| `PortalEntity` | Rappresenta un'entità interagibile che attiva un trasferimento tra mondi |
| `Entities` | Classe utility che fornisce conversioni sicure verso capacità opzionali come `Interactable` e `Named` |

## Mondo e movimento

| Classe | Responsabilità |
|---|---|
| `WorldInstance` | Identifica un mondo runtime, contiene la relativa `WorldMap` |
| `StandardWorldMap` | Coordina la griglia delle celle e le posizioni delle entità |
| `RectangularGrid` | Memorizza e valida una griglia rettangolare di celle |
| `SingleEntityMap` | Mantiene in memoria la posizione delle entità, ammettendo una sola entità per cella |
| `StandardMovementSystem` | Valida un tentativo di movimento e aggiorna orientamento o posizione |
| `MovementCommand` | Raggruppa entità e direzione di un tentativo di movimento |
| `Direction` | Definisce le quattro direzioni cardinali |
| `StandardWorldStateManager` | Gestisce le operazioni di alto livello relative a un'insieme di mondi |
| `WorldTransferData` | Descrive sorgente, destinazione e posizione finale di un trasferimento |

## Interazioni e storia

| Classe | Responsabilità |
|---|---|
| `Interaction` | Descrive una combinazione immutabile di condizioni ed effetti |
| `InteractionBuilder` | Permette di costruire un'interazione valida |
| `StandardInteractionSystem` | Seleziona l'unica interazione valida nel contesto corrente e ne applica gli effetti |
| `StoryStepCondition` | Verifica che la storia si trovi in uno specifico stato |
| `DialogueEffect` | Avvia un dialogo |
| `GiveItemEffect` | Crea una nuova istanza di oggetto e prova ad aggiungerla all'inventario |
| `StoryEffect` | Fa avanzare lo stato della storia |
| `SwitchWorldEffect` | Trasferisce il player aggiornando il mondo corrente |
| `StandardStoryStateManager` | Gestisce lo stato narrativo |
| `InteractionLibrary` | Costruisce il catalogo delle interazioni previste dalla versione attuale |


## Dialoghi

| Classe | Responsabilità |
|---|---|
| `Dialogue` | Rappresenta una sequenza immutabile di battute |
| `DialogueLine` | Conserva speaker e template testuale di una battuta |
| `StandardDialogueStateManager` |  Gestisce i dialoghi nel gioco controllandone l'avanzamento |
| `StandardDialogueLineResolver` | Risolve lo speaker runtime e sostituisce le variabili nel testo |
| `ResolvedDialogueLine` | Trasporta nome dello speaker e testo già risolto (pronto per l'esposizione all'utente) |

## Inventario e oggetti

| Classe | Responsabilità |
|---|---|
| `FixedSizeInventory` | Gestisce un inventario a numero fisso di slot, mettendo a disposizione operazioni di base|
| `StandardInventorySlot` | Conserva l'eventuale oggetto associato a uno specifico `SlotIndex` |
| `SlotIndex` | Rappresenta l'indice di uno slot |
| `ItemDefinition` | Contiene i dati condivisi da tutte le istanze dello stesso oggetto |
| `ItemInstance` | Rappresenta una specifica istanza runtime con identità propria |
| `ItemInstanceFactory` | Crea nuove istanze o ripristina istanze con un identificatore esistente |

## Bootstrap e mapper

| Classe | Responsabilità |
|---|---|
| `StandardGameBootstrapper` | Sceglie tra nuova partita e ripristino allo scopo di costruire il `GameContext` |
| `GameConfigBuilder` | Costruisce il catalogo delle configurazioni |
| `GameConfigCatalog` | Rappresenta configurazioni e risorse necessarie alla costruzione del gioco |
| `StandardWorldsBuilder` | Crea o ripristina tutti i mondi, li popola e restituisce i mondi costruiti insieme all'istanza del player|
| `WorldMapper` | crea o ripristina un mondo vuoto |
| `PlayerMapper` | Crea o ripristina il player |
| `NpcMapper` | Crea o ripristina NPC risolvendo le relative interazioni |
| `PortalMapper` | Crea un portale e la sua interazione di trasferimento |
| `ItemMapper` | Crea o ripristina un'istanza di oggetto |
| `InventoryMapper` | Ripristina un inventario a partire dai dati salvati |
| `DialogueMapper` | Crea un dialogo |

## Persistenza e caricamento

| Classe | Responsabilità |
|---|---|
| `GsonFileManager` | Fornisce lettura e scrittura JSON comuni alle implementazioni Gson |
| `GsonLoader` | Espone caricamento generico di oggetti e liste |
| `GsonGameConfigLoader` | Conosce quali DTO caricare per ogni file di configurazione |
| `GsonGameSaveRepository` | Implementa lettura e scrittura del salvataggio JSON |
| `TypeWrapper` | Costruisce il `Type` necessario a Gson per deserializzare liste generiche |
| `GamePaths` | Centralizza i percorsi di configurazioni e salvataggio |

## Controller e GUI JavaFX

| Classe | Responsabilità |
|---|---|
| `GameViewController` | Interpreta gli input dell'utente instradandoli al controller applicativo o alla GUI |
| `GameRenderer` | Coordina il rendering di mappa e inventario |
| `MapRenderer` | Disegna celle ed entità sul `Canvas` |
| `InventoryRenderer` | Costruisce l'inventario con i suoi slot |
| `DialogueView` | Mostra o nasconde il dialogo |
| `SpriteCatalog` | Risolve e mantiene in cache gli sprite caricati dalle risorse |
