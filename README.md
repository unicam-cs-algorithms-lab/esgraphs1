# Graphs 1 - Rappresentazione dei grafi (ASDL 2026/2027)

## Obiettivo

Implementare **due rappresentazioni differenti** della stessa astrazione: un grafo **non orientato** con mappa di adiacenza, e un grafo **orientato** con matrice di adiacenza. Questa esercitazione non richiede Prim, Dijkstra o altre tecniche di ottimizzazione sui grafi.

## Architettura comune

- `Graph<L>` è una **classe astratta**, indipendente dalla struttura dati; descrive le operazioni comuni su nodi, archi, adiacenze e gradi. Alcune operazioni sono **facoltative**: possono lanciare `UnsupportedOperationException` nella rappresentazione che non le supporta.
- `GraphNode<L>` è il nodo con **etichetta** immutabile e metadati di visita modificabili (`color`, distanze, `previous`, tempi). L'identità/equivalenza si basa sull'etichetta, non sui metadati.
- `GraphEdge<L>` collega due nodi; contiene il flag `directed` e un peso facoltativo (`Double.NaN` indica non pesato). **Il peso non partecipa a `equals` o `hashCode`**. L'ordine degli estremi conta solo per gli archi orientati.
- Queste tre classi sono fornite complete. Sono **identiche** anche nel progetto `graphs2` della prossima esercitazione.

## Parte A - `MapAdjacentListUndirectedGraph<L>`

Rappresentazione: `Map<GraphNode<L>, Set<GraphEdge<L>>>`. Ogni arco non orientato compare nell'insieme di adiacenza dei **due estremi**, ma è contato una sola volta da `edgeCount()` e `getEdges()`. I nodi isolati sono chiavi associate a un insieme vuoto. Un cappio viene contato una sola volta e il nodo risulta adiacente a se stesso. Le collezioni restituite sono copie difensive.

**Metodi da implementare:** `nodeCount`, `edgeCount`, `getNodes`, `addNode`, `containsNode`, `getNodeOf`, `getAdjacentNodesOf`, `getEdges`, `addEdge`, `containsEdge`, `getEdgesOf`. Partire dai contatori e dalle operazioni sui nodi, poi procedere con adiacenze, inserimento/ricerca degli archi. Il progetto mantiene **non supportate** la rimozione di nodi/archi, la ricerca mediante indice e gli archi entranti, in accordo con la Javadoc originale: non occorre implementarle.

## Parte B - `AdjacencyMatrixDirectedGraph<L>`

Rappresentazione: `nodes` assegna un indice ai nodi e `matrix[i][j]` memorizza l'arco **da i a j** oppure `null`. Il controllo della presenza dell'arco va fatto sulla cella, non sul peso. Un eventuale cappio occupa una sola cella diagonale. L'aggiunta o rimozione di un nodo cambia la dimensione della matrice e può modificare gli indici.

**Metodi da implementare:** `addNode`, `removeNode`, `getNodeOf`, `getNodeIndexOf`, `getAdjacentNodesOf`, `getPredecessorNodesOf`, `addEdge`, `removeEdge`, `containsEdge`, `getEdges`, `getEdgesOf`, `getIngoingEdgesOf`. Aggiornare la matrice quando cambiano i nodi; distinguere sempre righe (archi uscenti) e colonne (entranti). Il costruttore, `clear`, `nodeCount`, `edgeCount`, `isDirected` e l'helper `requireIndex` sono già forniti.

## Contratti e test

`null` è rifiutato nei parametri di nodo/arco pertinenti. Inserire una chiave o un arco già presente restituisce `false`; un arco tra nodi assenti non è valido. Osservare che `A -> B` **non** implica `B -> A`. Non restituire collezioni modificabili che permettano di corrompere le strutture interne (utilizzare copie difensive per gli insiemi esposti).

L'ordine dell'iterazione di `HashMap`/`HashSet` non è garantito: i test confrontano **insiemi**, non posizioni arbitrarie. Completare una classe alla volta e lanciare ripetutamente i test; i test dei TODO possono fallire prima dell'implementazione.

## Progetto Maven e consegna

Da terminale nella cartella `graph-1`:

```bash
mvn test
mvn javadoc:javadoc
```

Java 8. Su Moodle consegnare **solo** `MapAdjacentListUndirectedGraph.java` e `AdjacencyMatrixDirectedGraph.java` nei package `it.unicam.cs.asdl.graphs1`. Le classi comuni e i test sono già forniti, ma devono essere consultati come parte del materiale didattico. Il progetto della soluzione è separato e usa il suffisso di package `graphs1sol`.
