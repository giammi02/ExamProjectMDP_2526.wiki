Le interfacce del progetto definiscono contratti tra componenti con responsabilità differenti. Sono state introdotte principalmente quando:

* può esistere più di un'implementazione dello stesso comportamento, anche in ottica futura;
* è necessario separare la logica applicativa da un dettaglio tecnico;
* una capacità deve essere condivisa da entità appartenenti a gerarchie differenti;
* un componente di alto livello non deve dipendere direttamente da una classe concreta.

Non è stata creata un'interfaccia per ogni classe. Mapper, renderer e DTO hanno attualmente una sola implementazione circoscritta: aggiungere un contratto anche per questi componenti avrebbe aumentato la complessità senza offrire un vantaggio concreto.

## Contratti applicativi

| Interfaccia | Implementazione attuale | Responsabilità |
|---|---|---|
| `GameEngine` | `StandardGameEngine` | Espone le operazioni principali del gameplay, come movimento, interazione e avanzamento dei dialoghi |
| `GameController` | `StandardGameController` | Espone i comandi del gioco e del salvataggio |
| `GameSaveService` | `StandardGameSaveService` | Rappresenta il caso d'uso di salvataggio senza esporre mapper, DTO o repository al chiamante |
| `GameSaveMapper` | `StandardGameSaveMapper` | Definisce la conversione dal `GameContext` alla rappresentazione del salvataggio `GameSaveDTO` |
| `GameSaveRepository` | `GsonGameSaveRepository` | Definisce le operazioni di verifica, lettura e scrittura di un salvataggio, senza imporre un formato specifico |


## Bootstrap

| Interfaccia | Implementazione attuale | Responsabilità |
|---|---|---|
| `GameBootstrapper` | `StandardGameBootstrapper` | Definisce la costruzione del `GameContext` iniziale, scegliendo tra nuova partita e ripristino |
| `ConfigCatalogBuilder` | `GameConfigBuilder` | Definisce la costruzione del catalogo delle configurazioni necessarie al bootstrap |
| `GameConfigLoader` | `GsonGameConfigLoader` | Espone le operazioni di caricamento dei DTO senza vincolare il bootstrap a Gson |
| `WorldsBuilder` | `StandardWorldsBuilder` | Definisce la creazione di nuovi mondi e il loro ripristino da un salvataggio |

## Sistemi e state manager

| Interfaccia | Implementazione attuale | Responsabilità |
|---|---|---|
| `MovementSystem` | `StandardMovementSystem` | Gestisce i tentativi di movimento all'interno di una `WorldMap` |
| `InteractionSystem` | `StandardInteractionSystem` | Gestisce la selezione e l'esecuzione delle interazioni disponibili |
| `DialogueLineResolver` | `StandardDialogueLineResolver` | Trasforma una `DialogueLine` in una battuta pronta per essere mostrata, risolvendo speaker e placeholders |
| `DialogueStateManager` | `StandardDialogueStateManager` | Definisce la gestione del dialogo attualmente attivo e del suo avanzamento |
| `StoryStateManager` | `StandardStoryStateManager` | Definisce l'accesso e l'avanzamento dello stato narrativo |
| `WorldStateManager` | `StandardWorldStateManager` | Definisce la gestione dei mondi runtime, del mondo corrente e dei trasferimenti tra mappe |
| `InstanceIdGenerator` | `StandardInstanceIdGenerator` | Definisce la produzione centralizzata degli identificatori delle istanze runtime |


## Entità e capability

Le capability sono interfacce piccole che rappresentano caratteristiche opzionali delle entità.

| Interfaccia | Implementazioni principali | Capacità rappresentata |
|---|---|---|
| `Entity` | `Player`, `NPC`, `PortalEntity` | Possedere un `InstanceId` e un `ResourceId` |
| `Named` | `Player`, `NPC` | Possedere ed esporre un nome |
| `Directionable` | `Player`, `NPC` | Possedere un orientamento modificabile |
| `Interactable` | `NPC`, `PortalEntity` | Esporre un insieme di interazioni disponibili |
| `HasInventory` | `Player` | Possedere un inventario |

Le classi concrete combinano solamente le capacità necessarie:

```text
Player
├── Entity
├── Named
├── Directionable
└── HasInventory

NPC
├── Entity
├── Named
├── Directionable
└── Interactable

PortalEntity
├── Entity
└── Interactable