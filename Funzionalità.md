La versione attuale di **Cassandra's Village** propone una breve esperienza RPG: il giocatore può esplorare il mondo, parlare con i personaggi, seguire una semplice progressione narrativa, ricevere un oggetto e salvare la partita.

Il contenuto è volutamente limitato. L'obiettivo del progetto è dimostrare il funzionamento coordinato dei diversi sistemi, più che realizzare un gioco esteso.

## 🏃​ Esplorazione e Movimento

Il giocatore può esplorare i mondi presenti, al momento ne sono stati implementati due:

- il mondo esterno principale;
- il negozio del mago. 

I mondi sono sono organizzati su delle mappe bidimensionali, griglie rettangolari.

Il sistema di movimento gestisce gli spostamenti del player, verificando:

- i confini della mappa;
- la possibilità di calpestamento della cella di destinazione;
- la presenza di altre entità;
- la direzione verso cui è orientato il personaggio.

Quando viene scelta una direzione diversa da quella corrente, il primo comando orienta il personaggio; un comando successivo nella stessa direzione tenta il movimento.

Le coordinate seguono la convenzione tipica delle interfacce grafiche:

- `(0, 0)` si trova in alto a sinistra;
- `x` aumenta verso destra;
- `y` aumenta verso il basso;
- le celle sono memorizzate come `grid[y][x]`.

## 👥​ Interazioni

Il giocatore può provare a interagire con le entità che si trova nella cella davanti a lui premendo `E`, le entità con cui è possibile interagire implementano l'interfaccia "Interactable", la quale mette a disposizione un insieme di interazioni.

Il sistema seleziona l'interazione le cui condizioni risultano soddisfatte nello stato corrente. Se nessuna interazione è applicabile, il comando non produce effetti; se più interazioni risultano valide contemporaneamente, viene segnalata un'incoerenza.

Un'interazione può applicare più effetti in sequenza. Nella versione corrente sono presenti effetti per:

- avviare un dialogo;
- consegnare un oggetto (da NPC a Player);
- avanzare lo stato della storia;
- cambiare mondo.

## 🗺️​ Mappe e portali

I portali sono entità interagibili. La loro interazione trasferisce il player dal mondo corrente a una posizione prestabilita del mondo di destinazione.

## 🙍‍♂️ NPC

Gli NPC sono entità interagibili. Nella attuale implementazioni ci sono due NPC, un amico (Francesco) nel mondo esterno principale, e il mago del villaggio, all'interno del suo negozio. Entrambi gli NPC hanno delle interazioni disponibili, interagire con loro produrrà anche l'avanzamento della storia.

## 💬​ Dialoghi

I dialoghi sono caricati da JSON e contengono un lista di battute. Ogni battuta è formata dall'id della speaker e dal testo di quella parte di dialogo.

Al momento della visualizzazione, il resolver del dialoghi:

- cerca lo speaker tra le entità del mondo corrente;
- recupera il suo nome runtime;
- sostituisce placeholders come `{playerName}` e `{speakerName}` con i nomi delle entità;
- produce una una battuta pronta per essere esposta nella GUI.

Durante un dialogo il movimento del player è disabilitato. Le battute vengono avanzate con `Space`; dopo l'ultima battuta, una pressione successiva chiude il pannello.

## 🎒​ Inventario e oggetti

Il player possiede un inventario a dimensione fissa, attualmente composto da dieci slot.

Gli oggetti distinguono:

- `ItemDefinition`, che contiene i dati condivisi come nome, descrizione e `ResourceId`;
- `ItemInstance`, che rappresenta l'oggetto runtime e possiede un `InstanceId` univoco.

Durante la storia il mago consegna al player la Pietra di Nettuno. L'inventario può essere mostrato o nascosto premendo `I`.

La versione corrente permette di visualizzare gli oggetti, ma non di selezionarli, utilizzarli, spostarli o eliminarli tramite GUI.

## 💾​ Salvataggio e caricamento

Il pulsante **Salva progressi** registra lo stato della partita in formato JSON.

Vengono salvati:

- i mondi runtime;
- posizione e orientamento del player;
- posizione e orientamento degli NPC;
- contenuto dell'inventario;
- stato corrente della storia;
- prossimo valore disponibile per gli `InstanceId`.

All'avvio, se il file di salvataggio è presente, la partita viene caricata automaticamente. In caso contrario viene costruito un nuovo stato a partire dai file di configurazione.

La versione corrente utilizza un solo slot di salvataggio e non presenta un menu per scegliere tra nuova partita e caricamento.

## 🕹️ Comandi

| Comando | Azione |
|---|---|
| `W` | Orienta o muove verso l'alto |
| `A` | Orienta o muove verso sinistra |
| `S` | Orienta o muove verso il basso |
| `D` | Orienta o muove verso destra |
| `E` | Interagisce con l'entità davanti al player |
| `I` | Mostra o nasconde l'inventario |
| `Space` | Avanza il dialogo corrente |
| Pulsante di salvataggio | Salva i progressi |

## 🙅‍♂️​ Funzionalità non incluse

La versione consegnata non comprende:

- missioni multiple;
- combattimento;
- nemici controllati dal gioco;
- statistiche o livelli del personaggio;
- utilizzo attivo degli oggetti;
- animazioni degli sprite;
- selezione di più salvataggi.

Queste assenze delimitano il contenuto della prima versione, i principali punti di estensione sono descritti nella pagina dedicata all'[Estendibilità](Estendibilità).