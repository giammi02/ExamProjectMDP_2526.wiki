La persistenza utilizza il formato JSON e distingue due categorie di dati:

* **configurazioni statiche**, che descrivono il contenuto del gioco;
* **salvataggio**, che rappresenta lo stato runtime di una partita.

I due concetti rimangono separati perché contengono informazioni differenti.

## Configurazioni statiche

I file presenti in `src/main/resources/json/config` descrivono gli elementi necessari alla creazione di una nuova partita.

| File | Contenuto |
|---|---|
| `worlds.json` | Griglie, spawn iniziali e composizione dei mondi |
| `player.json` | Identificatore, nome e dimensione dell'inventario del player |
| `npcs.json` | Nomi e interazioni associate agli NPC |
| `portals.json` | Collegamenti e posizioni di destinazione dei portali |
| `dialogues.json` | Speaker e testi delle battute |
| `items.json` | Nome e descrizione delle tipologie di oggetto |

I DTO corrispondenti ai dati JSON utilizzano tipi primitivi oppure facilmente serializzabili con gson (stringhe o enum). Durante il bootstrap, mapper e builder li convertono in `ResourceId`, entità, mondi e altri oggetti del dominio.

Le interazioni costituiscono un caso particolare: dialoghi, oggetti e riferimenti sono caricati dalle configurazioni, mentre condizioni ed effetti vengono composti in Java tramite `InteractionLibrary`.

## Caricamento delle configurazioni

Il caricamento segue questo flusso:

```text
File JSON
    ↓
GsonGameConfigLoader
    ↓
DTO di configurazione
    ↓
GameConfigBuilder
    ↓
GameConfigCatalog
    ↓
Mapper e WorldsBuilder
    ↓
GameContext
```

`GsonGameConfigLoader` implementa `GameConfigLoader` e delega le operazioni generiche a `GsonLoader`.

`GameConfigBuilder` organizza i dati caricati in registry indicizzati tramite `ResourceId`. `StandardWorldsBuilder` utilizza successivamente il catalogo per creare mondi ed entità runtime.

## Dati di salvataggio

Lo stato della partita viene rappresentato da `GameSaveDTO`, che contiene:

- prossimo valore disponibile per gli `InstanceId`;
- stato corrente della storia;
- lista dei mondi runtime.

Per ogni mondo vengono salvati:

- `InstanceId`;
- `ResourceId`;
- eventuale player presente;
- NPC presenti.

Per il player vengono conservati posizione, orientamento e inventario. Per gli NPC vengono conservati posizione e orientamento.

Ogni oggetto dell'inventario salva il proprio `InstanceId` e il `ResourceId` della relativa tipologia.

## ResourceId e InstanceId

La persistenza conserva entrambi gli identificatori perché svolgono ruoli differenti:

- `ResourceId` permette di recuperare la configurazione statica corretta;
- `InstanceId` mantiene l'identità della specifica istanza runtime.

Durante il ripristino, i dati salvati vengono quindi combinati con le configurazioni. Il nome di un NPC, ad esempio, proviene dal relativo `NpcConfigDTO`, mentre posizione, orientamento e identità runtime provengono da `NpcSaveDTO`. 

## Scrittura del salvataggio

Il salvataggio segue questo flusso:

```text
GameController
    ↓
GameSaveService
    ↓
GameSaveMapper
    ↓
GameSaveDTO
    ↓
GameSaveRepository
    ↓
GsonGameSaveRepository
    ↓
game_save.json
```

`StandardGameSaveService` coordina l'operazione.

`StandardGameSaveMapper` attraversa il `GameContext` e costruisce DTO privi di riferimenti agli oggetti runtime.

`GsonGameSaveRepository` utilizza `GsonFileManager` per serializzare il DTO e scriverlo sul filesystem.

Prima della scrittura, `GsonFileManager` crea automaticamente le directory mancanti. La cartella del salvataggio non deve quindi essere necessariamente presente nel repository Git.

## Ripristino della partita

All'avvio, `StandardGameBootstrapper` verifica la presenza del file:

- se il salvataggio non esiste, costruisce una nuova partita dalle configurazioni;
- se il salvataggio esiste, combina configurazioni e DTO di salvataggio.

`StandardWorldsBuilder` crea prima tutti i mondi senza entità. Successivamente ripristina player e NPC, ricostruisce l'inventario e ricrea i portali dalle configurazioni.

Il mondo corrente non viene salvato come informazione separata. `StandardWorldStateManager` lo individua cercando il mondo che contiene il player.

## Dati ricostruiti dalle configurazioni

Non tutti gli elementi devono essere duplicati nel salvataggio.

Vengono ricostruiti dalle configurazioni:

- struttura e celle dei mondi;
- nomi delle entità;
- interazioni degli NPC;
- portali;
- descrizioni degli oggetti;
- testi dei dialoghi.

Il salvataggio conserva soltanto le informazioni che possono cambiare durante una partita.