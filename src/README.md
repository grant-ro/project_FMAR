# FMAR —  Federated Multi-Agent Reasoning
**Tecnologie utilizzate:** HTML, CSS, Javascript
---

# Indice

- [Struttura del codice sorgente](#Struttura-del-codice-sorgente)
- [Come funziona FMAR](#Come-funziona-FMAR)
- [Interfaccia grafica](#Interfaccia-grafica)
- [Avvio applicazione](#Avvio-applicazione)


# Struttura del codice sorgente
Qui è descritta la struttura che caratterizza il progetto al termine dell'intera procedura di installazione

```text
project_FMAR/
│
├── src/                  # Codice sorgente
    ├── app.py                # Punto d'ingresso dell'applicazione 
    ├── core/                 # Codice dell'applicazione
        ├── simulation/                 # Codice della simulazione del prototipo
    ├── templates/            # Gui dell'applicazione
    ├── utils/                # Utilities del progetto
    └── README.md             # Documentazione relativa al codice sorgente 
```

# Come funziona FMAR
Il prototipo FMAR implementa un sistema distribuito di agenti intelligenti, associati ai singoli nodi della rete, in grado di monitorare il proprio contesto operativo, individuare situazioni anomale e generare strategie di intervento. Il sistema prevede inoltre un meccanismo di validazione collaborativa, progettato per individuare e contrastare eventuali comportamenti malevoli, ovvero interventi che, anziché risolvere una situazione critica, rischiano di comprometterla ulteriormente.

Il codice che implementa il prototipo FMAR è contenuto nella directory core/simulation.

## 1. Struttura generale

L'architettura prevede l'associazione di un agente intelligente a ciascun nodo della rete. Ogni agente opera in maniera autonoma, monitorando esclusivamente la propria area di competenza e analizzando le informazioni disponibili al suo interno.

Il funzionamento dell'agente si basa su due categorie di parametri:

- **Measured Parameters**: rappresentano le informazioni che l'agente può osservare e misurare all'interno della propria area di competenza.

- **Manipulated Parameters**: rappresentano i parametri sui quali l'agente può intervenire per modificare il comportamento del nodo e dei relativi collegamenti.

Sulla base dei measured parameters, l'agente determina se il nodo si trova in una condizione di funzionamento normale oppure in una situazione critica/anomala.

## 2. Gestione delle situazioni normali e critiche

Il comportamento dell'agente varia in funzione dello stato rilevato.

- **Situazione normale**
Quando il nodo non si trova in una situazione critica, esso opera normalmente: l'agente interviene sui manipulated parameters applicando comportamenti predefiniti e programmabili, basati su regole e configurazioni stabilite a priori.

- **Situazione critica**
Quando viene rilevata un'anomalia, l'agente attiva un processo di ragionamento intelligente finalizzato alla generazione di un insight, ovvero una possibile strategia di intervento che determina una nuova valorizzazione dei manipulated parameters.

Per orientare il processo decisionale, ogni nodo dispone di uno o più goal, selezionabili e configurabili all'interno del file: data/input/config/topology.json

I goal definiscono gli obiettivi che l'agente deve perseguire. 
Questa configurabilità permette, ad esempio, di assegnare priorità differenti ai parametri di qualità del collegamento in funzione delle caratteristiche e delle esigenze dei singoli nodi.


## 3. Processo di generazione degli insight

Per ridurre i tempi di risposta in presenza di situazioni critiche, FMAR adotta un processo decisionale gerarchico relativamente al processo di ragionamento intelligente per la generazione dell'insight di intervento. Tale processo gerarchico privilegia il riutilizzo della conoscenza già acquisita, ricorrendo all'intelligenza artificiale soltanto quando necessario.

Il processo si articola in tre livelli successivi:

1. Ricerca nella conoscenza locale dell'agente.

2. Ricerca nella conoscenza distribuita della rete (DLT).

3. Generazione di un nuovo insight mediante intelligenza artificiale.


### 3.1 Conoscenza locale

Ogni agente dispone di una propria conoscenza locale, esclusiva e in costante evoluzione.

Ogni volta che affronta una situazione critica, l'agente può acquisire una nuova conoscenza, costituita da una coppia di valori:
- measured_parameters: il contesto osservato durante la situazione critica.
- manipulated_parameters: i valori dei parametri associati alla strategia di intervento individuata.

In questo modo, l'agente costruisce progressivamente un archivio di esperienze pregresse, che può essere riutilizzato per affrontare situazioni analoghe.

Quando viene rilevata una nuova anomalia, l'agente ricerca nella propria conoscenza locale le esperienze associate allo stesso goal, individuando i k-nearest neighbors (k-NN) più simili al contesto corrente.

La ricerca si basa esclusivamente sui measured parameters e utilizza una distanza euclidea pesata, che consente di attribuire un'importanza differente ai singoli parametri.

I pesi associati ai parametri sono configurabili nel file:data/input/config/simulation_parameters.json. Attribuendo lo stesso peso a tutti i parametri, la distanza  risultante coincide con la normale distanza euclidea.

Oltre al parametro k, che determina il numero massimo di vicini da considerare, è presente il parametro max_distance, che definisce la distanza massima ammissibile affinché una conoscenza venga considerata sufficientemente simile al contesto corrente.

La combinazione di questi parametri permette di controllare il grado di affidabilità riposto nella conoscenza pregressa: valori più restrittivi di max_distance favoriscono il riutilizzo di esperienze soltanto in presenza di contesti molto simili, mentre valori maggiori rendono il criterio di selezione più permissivo.


### Calcolo del nuovo insight

Se la ricerca restituisce almeno una conoscenza valida, il processo di ragionamento intelligente termina e l'agente determina il nuovo insight secondo le seguenti modalità:

- **Distanza nulla**: se viene individuata almeno una conoscenza con distanza pari a zero, l'agente riutilizza direttamente l'insight associato, poiché il contesto corrente coincide con quello già affrontato.

- **Distanza maggiore di zero**: in assenza di corrispondenze esatte, l'agente calcola un nuovo insight attraverso una media pesata degli insight associati alle conoscenze individuate.

La media viene calcolata separatamente per ciascun manipulated parameter. Il contributo di ogni conoscenza è proporzionale alla sua similarità con il contesto corrente:, cioè inversamente proporzionale alla distanza tra la conoscenza passata e il contesto corrente: le esperienze più vicine influenzano maggiormente il valore del nuovo insight.

Il parametro k determina quindi quante esperienze possono contribuire al massimo alla costruzione della nuova strategia.

### 3.2 Conoscenza distribuita (DLT)

Se la ricerca nella conoscenza locale non restituisce risultati, l'agente estende la ricerca alla conoscenza distribuita, denominata DLT.

La DLT rappresenta un archivio condiviso tra i nodi della rete, alimentato dalle esperienze acquisite dai singoli agenti.

Ogni volta che un agente produce e applica un nuovo insight, questo viene inserito sia nella propria conoscenza locale sia nella conoscenza distribuita, rendendolo disponibile agli altri nodi.

La ricerca nella DLT riprende i principi già descritti per la conoscenza locale, utilizzando i parametri k, max_distance, la distanza tra i contesti e il calcolo della media pesata.

La differenza principale riguarda la tecnica di ricerca adottata.

A causa delle dimensioni potenzialmente maggiori della conoscenza distribuita, una ricerca esatta risulterebbe più onerosa in termini computazionali. Per questo motivo, FMAR utilizza FAISS (Facebook AI Similarity Search), una libreria progettata per effettuare ricerche efficienti di similarità tra vettori.

In questo contesto viene adottata una ricerca approssimata dei vicini più prossimi (Approximate Nearest Neighbors, ANN), che permette di ridurre significativamente i tempi di ricerca rinunciando alla garanzia di individuare sempre i vicini matematicamente più prossimi.

Questo compromesso consente di mantenere tempi di risposta contenuti anche quando la quantità di conoscenza condivisa cresce considerevolmente.

Il calcolo della nuova insight a partire dai risultati della ricerca nel DLT prosegue esattamente nello stesso modo della ricerca nella conoscenza locale.

### 3.3 Generazione di un nuovo insight tramite intelligenza artificiale

Se anche la ricerca nella DLT non produce risultati, l'agente considera la situazione come un caso nuovo, mai affrontato in precedenza.

Soltanto a questo punto viene attivato direttamente il modello di intelligenza artificiale per generare un nuovo insight da zero.

A seconda della configurazione, la generazione può essere affidata a un modello SLM oppure a un modello DQN.

È importante sottolineare che l'intelligenza artificiale non viene necessariamente adoperata a ogni situazione critica: anche gli insight recuperati dalla conoscenza locale e distribuita sono stati originariamente generati mediante AI. Il riutilizzo delle esperienze consente semplicemente di ridurre il ricorso diretto ai modelli intelligenti e, di conseguenza, i tempi di risposta, ma in situazioni anomale si ricorre sempre a una conoscenza prodotta da un'intelligenza artificiale. 


## 4. Validazione collaborativa degli insight

L'agente che genera un insight non lo applica immediatamente. Prima di procedere, sottopone la strategia individuata a un processo di validazione collaborativa, finalizzato a verificare che l'intervento proposto sia effettivamente corretto e non introduca comportamenti scorretti o malevoli.

Il nodo che ha generato l'insight viene denominato nodo sorgente.

### 4.1 Diffusione dell'insight nella rete

Una volta generato l'insight, il nodo sorgente lo trasmette, insieme al contesto e goal a partire da quali l'ha generata, ai propri nodi adiacenti, ovvero a tutti i nodi con cui è collegato, indipendentemente dal fatto che il collegamento sia di tipo sorgente o destinazione  (cioè che il nodo sorgente ne sia sorgente o destinazione).

La propagazione utilizza un meccanismo basato sul parametro Time To Live (TTL):
1. il nodo sorgente invia l'insight ai nodi adiacenti, associandogli un valore TTL configurabile.
2. ogni nodo ricevente decrementa il TTL di un'unità.
3. se il TTL residuo lo consente, il nodo ritrasmette l'insight ai propri nodi adiacenti.
Il processo prosegue fino all'esaurimento del TTL.

Questo meccanismo permette di diffondere l'insight a tutti i nodi raggiungibili entro un numero di passi pari a TTL.
Il TTL è configurabile nel file: data/input/config/analysis_parameters.json

La sua configurazione influenza direttamente l'estensione del processo di validazione: valori ridotti limitano il numero di nodi coinvolti, riducendo potenzialmente i tempi di risposta, mentre valori maggiori consentono di raccogliere un numero più ampio di valutazioni.

Quest'ultima possibilità può risultare particolarmente utile quando è necessario analizzare conseguenze che potrebbero manifestarsi anche in aree della rete lontane dal nodo sorgente, come nel caso di una possibile congestione.

### 4.2 Valutazione dell'insight da parte dei nodi riceventi

Ogni nodo che riceve l'insight può partecipare al processo di validazione. La valutazione viene eseguita parallelamente dai rispettivi agenti e si articola in tre controlli successivi.

- **Primo controllo: verifica dei range**

Nel primo controllo, l'agente ricevente verifica che ciascun manipulated parameter dell'insight assuma un valore compreso nei limiti minimo e massimo consentiti, noti a tutti i nodi della rete.

Se anche un solo parametro risulta al di fuori del proprio intervallo ammesso, l'insight viene immediatamente respinto e il nodo esprime un voto negativo.
In questo caso, il processo di validazione per quel nodo termina.

- **Secondo controllo: confronto con la conoscenza locale**

Se il primo controllo viene superato, l'agente ricevente verifica se dispone di esperienze pregresse sufficientemente simili alla situazione corrente nella propria conoscenza locale, utilizzando gli stessi principi descritti in precedenza:
- selezione delle conoscenze associate allo stesso goal;
- ricerca dei k-nearest neighbors;
- applicazione della soglia max_distance;
- calcolo di un nuovo insight mediante media pesata.

L'insight così ottenuto viene denominato comparison_insight.

A questo punto, l'agente confronta la strategia proposta dal nodo sorgente con quella ricavata dalla propria conoscenza, ovvero la comparison insight, verificando parametro per parametro la differenza percentuale tra i rispettivi manipulated parameters.

L'insight viene approvata soltanto se la differenza percentuale relativa a ciascun parametro rimane al di sotto della soglia configurata in simulation_parameters.json.

Questa soglia, indicata come delta, permette di stabilire per ogni parametro quanto debbano essere simili i valori delle due strategie affinché l'intervento venga considerato accettabile.

È possibile configurare soglie differenti per i singoli parametri, attribuendo maggiore o minore rigidità al confronto in funzione della loro importanza.

Se tutti i parametri superano il confronto, l'insight viene considerato benevolo e la valutazione termina con esito positivo. In caso contrario, viene considerato malevolo e respinto.

- **Terzo controllo: validazione mediante intelligenza artificiale**

Il terzo controllo viene eseguito esclusivamente quando la ricerca nella conoscenza locale del nodo ricevente non restituisce risultati.
In assenza di esperienze pregresse utilizzabili, l'agente deve affidarsi alla propria capacità di ragionamento intelligente per valutare la strategia proposta dal nodo sorgente.

Ogni nodo dispone quindi di due ruoli distinti:
- Agente produttore: responsabile della generazione degli insight e della proposta di strategie di intervento.
- Agente valutatore: responsabile della verifica degli insight prodotti da altri nodi.

Il valutatore opera in funzione del goal associato all'insight e ha il compito di stabilire se, nel contesto considerato e rispetto all'obiettivo da perseguire, la strategia proposta sia corretta e applicabile.

Il risultato della valutazione è un voto binario: approvato oppure non approvato.


### 4.3 Raccolta dei voti e decisione finale

Il nodo sorgente raccoglie progressivamente i voti espressi dai nodi partecipanti alla validazione.

Il processo non richiede necessariamente la ricezione di tutte le valutazioni: il nodo sorgente attende il raggiungimento di una maggioranza numerica tale da rendere inequivocabile l'esito finale.

Al termine della raccolta dei voti si possono verificare due situazioni:
- **Maggioranza positiva**: l'insight viene approvato, applicato dal nodo sorgente e inserito sia nella sua conoscenza locale sia nella conoscenza distribuita della rete.
- **Maggioranza negativa** o impossibilità di raggiungere una maggioranza in **assenza di voti**: l'insight viene respinto e non viene applicato. Viene quindi attivato il processo di audit.

## 5. Intervento dell'Audit

L'Audit rappresenta un agente che opera a un livello gerarchico superiore rispetto agli agenti associati ai singoli nodi.

A differenza degli agenti locali, l'Audit è associato all'intera rete e dispone di capacità computazionali e di ragionamento superiori, oltre che di una visione complessiva del sistema che i singoli nodi non possiedono.

Il suo intervento viene richiesto quando un nodo, al termine dell'intero processo di ragionamento e validazione, non dispone ancora di una strategia applicabile.
In particolare, quando l'insight proposto non supera la validazione collaborativa, il nodo sorgente interroga l'Audit, delegandogli la risoluzione della situazione critica.

L'Audit utilizza direttamente il proprio modello di intelligenza artificiale per elaborare una soluzione alternativa, tenendo conto della visione d'insieme della rete.
L'insight prodotto dall'Audit viene quindi applicato dall'agente del nodo originario e registrato sia nella conoscenza locale di quest'ultimo sia nella conoscenza distribuita.
In questo modo, anche le soluzioni elaborate a livello gerarchico superiore contribuiscono all'evoluzione della conoscenza complessiva del sistema.

## 6 Gestione della fiducia e identificazione dei nodi malevoli
Oltre alla gestione delle situazioni critiche, il prototipo FMAR considera anche la possibilità che la rete sia soggetta ad attacchi informatici, introducendo un meccanismo per la gestione della fiducia nei confronti dei singoli nodi.

In particolare, si considera lo scenario in cui un nodo, inizialmente benevolo e correttamente funzionante, venga compromesso da un attacco informatico e inizi a manifestare comportamenti malevoli.

Un nodo compromesso potrebbe, ad esempio, generare insight errati, proponendo strategie di intervento che anziché risolvere una situazione critica ne aggravano le condizioni. Tali insight potrebbero essere successivamente sottoposti al processo di validazione collaborativa e, qualora approvati, essere inseriti nella DLT.

Questo comportamento rappresenta una minaccia significativa per il sistema: l'inserimento di conoscenze scorrette nell'archivio distribuito può infatti comprometterne progressivamente l'affidabilità, inducendo anche altri nodi benevoli a riutilizzare strategie errate e ad adottare comportamenti dannosi.

I nodi malevoli non rappresentano una minaccia esclusivamente nella fase di generazione degli insight, ma possono compromettere anche il processo di validazione collaborativa.

Un nodo malevolo, infatti, può esprimere intenzionalmente un voto negativo nei confronti di un insight corretto e benevolo, contribuendo a ostacolarne l'approvazione. In questo modo, i nodi compromessi possono influenzare negativamente il risultato della votazione, rallentare il processo decisionale e, in determinate circostanze, impedire il raggiungimento di una maggioranza favorevole.

Per contrastare questo fenomeno, FMAR introduce il concetto di natura del nodo, distinguendo tra nodi benevoli e nodi malevoli. Il monitoraggio e l'aggiornamento di questa informazione sono affidati all'Audit, attraverso un meccanismo basato sul calcolo di un trust score.

Il meccanismo di trust management dell'Audit assume quindi un ruolo fondamentale non soltanto nella protezione della qualità delle conoscenze condivise, ma anche nella salvaguardia dell'efficienza e dell'affidabilità dell'intero processo decisionale distribuito.

### 6.1 Classificazione dei nodi durante la validazione collaborativa

La natura dei nodi viene considerata durante il processo di validazione collaborativa degli insight.

Prima di avviare la validazione della propria strategia, il nodo sorgente interroga l'Audit per ottenere l'elenco dei nodi attualmente considerati benevoli.

La validazione viene quindi effettuata prendendo in considerazione esclusivamente i nodi classificati come benevoli, mentre i nodi considerati malevoli vengono esclusi dal processo di valutazione.

In questo modo, il sistema riduce l'influenza che eventuali nodi compromessi possono esercitare sulle decisioni collettive, riducendo la possibilità che nodi compromessi ostacolino le decisioni dei nodi benevoli.

Per questo si introduce il concetto di natura del nodo, ddi cui tiene traccia l'audit. così nel momento di validazione collettiva il nodo benevolo si informa da parte dell'audit quali sono i nodi noti al momento come beneovli e considera perla vlaidazione della propria azione soltanto i nodi finora noti come benevoli, ignorando quelli che sono consiedrati malevoli.


### 6.2 Trust score e aggiornamento della fiducia

L'Audit mantiene un trust score associato a ciascun nodo della rete, utilizzato per determinarne progressivamente il livello di affidabilità.

Inizialmente, il sistema assume che tutti i nodi siano benevoli, assegnando a ciascuno un trust score pari a 100.

Il valore viene successivamente aggiornato in funzione del comportamento osservato durante i processi di generazione e validazione collaborativa degli insight.

In particolare, ogni volta che viene generato un nuovo insight e completato il relativo processo di validazione, l'Audit aggiorna il trust score dei nodi coinvolti, considerando sia il nodo sorgente sia i nodi riceventi che hanno partecipato alla valutazione.

Le regole di aggiornamento sono le seguenti:
- Nodo sorgente
Il trust score del nodo che ha generato l'insight viene aggiornato in funzione dell'esito della validazione:

- **Esito negativo**: se l'insight viene respinto dalla validazione collaborativa, il trust score del nodo sorgente viene diminuito di un fattore pari a damage_score.

- **Esito positivo** per un nodo precedentemente classificato come malevolo: se un nodo già classificato come malevolo produce un insight che viene approvato, il suo trust score viene incrementato di un fattore pari a merit_score.

- Nodi riceventi
Per quanto riguarda i nodi che hanno partecipato alla validazione, l'Audit considera la coerenza tra il voto espresso da ciascun nodo e l'esito finale del processo.

In particolare, quando un nodo ricevente esprime un voto opposto rispetto all'esito della validazione, il suo trust score viene diminuito di un fattore pari a damage_score.

Questo meccanismo consente di valutare non soltanto l'affidabilità dei nodi che generano gli insight, ma anche quella dei nodi che contribuiscono alla loro validazione.

### 6.3 Classificazione in base al trust score

La classificazione della natura di ciascun nodo viene determinata confrontando il relativo trust score con una soglia denominata threshold:

Trust score inferiore a threshold: il nodo viene classificato come malevolo.

Trust score superiore a threshold: il nodo viene classificato come benevolo.

Il trust score rappresenta quindi una misura dinamica dell'affidabilità del nodo, che può variare nel tempo in funzione dei comportamenti osservati.

### 6.4  Configurazione del meccanismo di fiducia

Il comportamento dell'Audit è configurabile attraverso tre parametri, definiti nel file:data/input/config/analysis_parameters.json

I parametri sono:
- threshold: determina il valore minimo di trust score necessario affinché un nodo venga considerato benevolo.
- damage_score: definisce il fattore di penalizzazione applicato al trust score quando viene rilevato un comportamento incoerente con l'esito della validazione o quando viene generata un'insight non approvata.
- merit_score: definisce il fattore di incremento del trust score in caso di comportamento positivo da parte di un nodo precedentemente classificato come malevolo.

La configurazione di questi parametri permette di adattare il comportamento dell'Audit alle caratteristiche dello scenario simulato, determinando quanto il sistema debba essere restrittivo nella valutazione dell'affidabilità dei nodi.

Nel complesso, l'approccio adottato dall'Audit è volutamente prudenziale: il sistema tende a penalizzare i comportamenti sospetti più rapidamente di quanto premi quelli positivi. Il recupero della fiducia da parte di un nodo precedentemente classificato come malevolo richiede quindi evidenze positive, evitando che un singolo comportamento favorevole sia sufficiente a ripristinarne immediatamente l'affidabilità.


# Interfaccia grafica
Una volta avviata l'applicazione principale e aver effettuato l'accesso tramite browser web, viene visualizzata l'interfaccia grafica del sistema.

Essa è così composta: 
- Sezione infografica: consente di visualizzare la topologia corrente della rete, offrendo una sintesi e una rappresentazione grafica dei nodi e dei collegamenti.

- Short Simulation: permette di eseguire un singolo step della simulazione, a partire dalla generazione di un'anomalia fino alla validazione dell'insight prodotto in risposta. Durante questo processo vengono inoltre aggiornati i trust score di tutti i nodi che hanno partecipato allo step.

- Dataset Generation: consente di generare dataset destinati all'addestramento di un modello SLM, sulla base di uno specifico insieme di parametri.

**NOTA: Aggiornamento dinamico della configurazione**

L'applicazione è stata progettata per recepire dinamicamente le modifiche apportate ai file contenuti nella directory data/input/config.

In particolare, è possibile creare, modificare o aggiornare i file di configurazione, inclusi quelli relativi alla topologia della rete, anche mentre l'applicazione è in esecuzione.

Il sistema è in grado di rilevare tali modifiche e proseguire il proprio funzionamento utilizzando le nuove configurazioni, senza richiedere il riavvio dell'applicazione.

Anche l'interfaccia grafica recepisce queste variazioni e aggiorna le informazioni visualizzate, mantenendole allineate alla configurazione effettivamente utilizzata dall'applicazione.


Per ulteriori informazioni sulle possibilità di configurazione dell'applicazione e sui parametri disponibili, consultare il README dedicato alla configurazione:
[README](data/README.md)



## 1. Sezione infografica
La sezione grafica fornisce una panoramica della topologia corrente della rete, caricata dal file:data/input/config/topology.json
Informazioni generali sulla rete

La sezione presenta una serie di informazioni sintetiche relative alla topologia attualmente caricata:
- NETWORK: nome della rete.
- NODI: numero complessivo di nodi che compongono la rete.
- COLLEGAMENTI: numero totale di collegamenti presenti nella topologia.
- OBIETTIVI: numero complessivo di goal associati alla rete.
- Dettaglio obiettivi della rete: riporta l'elenco dei goal definiti per la rete, specificando per ciascuno il relativo identificativo e una breve descrizione. Permette quindi di consultare rapidamente gli obiettivi che orientano il comportamento degli agenti associati ai singoli nodi.
-Descrizione della rete: descrizione completa della rete, così come definita nella configurazione della topologia.
- Topology Graph

### Topology graph
La sezione Topology Graph offre una rappresentazione grafica e spaziale della rete, consentendo di visualizzare la disposizione dei nodi e dei relativi collegamenti.

Il grafo è realizzato mediante la libreria Cytoscape.js ed è costantemente aggiornato in funzione delle informazioni provenienti dalla simulazione.

Sono disponibili due comandi per gestire la disposizione grafica:
-Adatta: ridimensiona e adatta il grafo allo spazio disponibile nell'interfaccia.
- Ridisponi: ricalcola la disposizione spaziale dei nodi e dei collegamenti. Questa funzionalità è utile quando il layout calcolato automaticamente non risulta sufficientemente chiaro o soddisfacente dal punto di vista visivo.

Si precisa che la leggibilità del grafo dipende anche dalla complessità della topologia: un numero elevato di nodi e collegamenti può rendere la rappresentazione visivamente più articolata e difficile da interpretare. Il grafo offre una leggibilità particolarmente efficace in presenza di topologie contenute, indicativamente con meno di dieci nodi.

### Rappresentazione degli elementi
All'interno del grafo, gli elementi della rete vengono rappresentati secondo le seguenti convenzioni:
- Nodi: rappresentati mediante elementi circolari, all'interno dei quali viene visualizzato il nome del nodo.
- Collegamenti: rappresentati mediante frecce grigie orientate, che partono dal nodo sorgente e puntano verso il nodo destinazione.

### Tooltip e informazioni dettagliate
Il grafo mette a disposizione un sistema di tooltip interattivi, che permette di consultare informazioni aggiuntive sugli elementi della rete.

Il tooltip è un riquadro informativo che compare quando l'utente porta il puntatore del mouse sopra un nodo o un collegamento o lo clicca. Scompare quando il puntatore viene spostato al di fuori dell'elemento oppure quando si clicca su uno spazio vuoto del grafo.

Le informazioni mostrate variano in funzione dell'elemento selezionato.
- Informazioni relative ai nodi: Nome del nodo, Identificativo del nodo, Natura reale del nodo, ovvero la sua classificazione come benevolo o malevolo, Elenco dei goal associati al nodo, con i rispettivi identificativi e descrizioni.

-Informazioni relative ai collegamenti:Identificativo del collegamento, Identificativo del nodo sorgente, Identificativo del nodo destinazione.

Questa funzionalità consente di esplorare interattivamente la topologia, ottenendo informazioni dettagliate sui singoli elementi senza dover consultare direttamente i file di configurazione.

## 2. Short simulation
L'applicazione è stata sviluppata con l'obiettivo di testare e valutare le potenzialità del prototipo FMAR, concentrandosi in particolare su tre aspetti fondamentali:

- Capacità di risoluzione delle anomalie: valutazione dell'efficacia del prototipo nel risolvere situazioni critiche.

- Rapidità di risposta: misurazione dei tempi necessari per elaborare una strategia di intervento a seguito del rilevamento di un'anomalia.

- Rilevamento e resistenza agli attacchi: valutazione della capacità del sistema di identificare comportamenti malevoli e proteggere la rete da eventuali tentativi di compromissione.

A tale scopo,l'applicazione dà a disposizione di effettuare una simulazione completa passo per passo, grazie al pannello short simualtion.
Quest'ultimo permette alla prima esecuzione


# Avvio applicazione 


