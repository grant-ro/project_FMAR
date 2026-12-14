# FMAR — Federated Multi-Agent Reasoning

---

# Indice

- [Struttura della directory `data`](#struttura-della-directory-data)
- [Configurazione della simulazione](#configurazione-della-simulazione)
  - [File di configurazione disponibili](#file-di-configurazione-disponibili)
  - [`topology.json`](#topologyjson)
  - [`simulation_parameters.json`](#simulation_parametersjson)
  - [`analysis_parameters.json`](#analysis_parametersjson)
- [Configurazione della valutazione dei modelli](#configurazione-della-valutazione-dei-modelli)

---

# Struttura della directory `data`

Questa sezione descrive l'organizzazione della directory `data` al termine della procedura di installazione del progetto.

```text
project_FMAR/
│
└── data/
    │
    ├── input/
    │   │
    │   ├── config/
    │   │   ├── analysis_parameters.json
    │   │   ├── topology.json
    │   │   ├── topology_for_SLM.json
    │   │   ├── simulation_parameters.json
    │   │   └── simulation_parameters_for_SLM.json
    │   │
    │   └── evaluation/
    │       └── config.json
    │
    └── README.md
```

La directory `data` raccoglie i file necessari alla configurazione e all'esecuzione delle simulazioni, oltre ai dati di input utilizzati per l'utility di valutazione dei modelli.

In particolare, la directory `data/input/config` contiene i file che definiscono:
- la topologia della rete, comprende i nodi, i collegamenti e gli obiettivi (*goals*) che caratterizzano la rete.
- i parametri misurati e manipolabili durante la simulazione;
- i parametri che regolano i processi di analisi, validazione collaborativa e trust management.

La directory `data/input/evaluation` contiene invece i dati utilizzati per testare le capacità di generazione e valutazione degli insight da parte dei modelli linguistici.

# Configurazione della simulazione

Una caratteristica fondamentale di FMAR è l'elevata configurabilità del prototipo. L'utente può infatti modificare la topologia della rete, i parametri di simulazione e quelli di analisi, adattando il comportamento del sistema agli scenari che intende sperimentare. Egli può fare ciò modificando i file di configurazione di esempio forniti con la distribuzione del progetto, ma anche creando autonomamente nuovi file di configurazione, purché rispettino i vincoli strutturali e i requisiti descritti nelle sezioni seguenti.

## File di configurazione disponibili
Come anticipato, il progetto viene distribuito con alcuni file di configurazione di esempio, organizzati in due versioni per la topologia e i parametri di simulazione:
- `topology.json` e `simulation_parameters.json`;
- `topology_for_SLM.json` e `simulation_parameters_for_SLM.json`.

La presenza di queste due versioni deriva dall'evoluzione del progetto e dalle diverse modalità di reasoning implementate e, in particolare, al livello di specializzazione dei modelli di intelligenza artificiale utilizzati

**Configurazioni `for_SLM`**
I file `topology_for_SLM.json` e `simulation_parameters_for_SLM.json` sono stati utilizzati durante lo sviluppo del progetto, quando il prototipo era principalmente orientato all'impiego di Small Language Models (SLM).
Queste configurazioni sono compatibili con le modalità di reasoning basate su SLM, compresa la modalità `Traffic_SLM`, il cui modello specializzato è stato addestrato facendo riferimento a questa specifica topologia, in particolare ai goals di riferimento,  e ai relativi parametri di simulazione. Dunque, i file `topology_for_SLM.json` e `simulation_parameters_for_SLM.json` costituiscono la configurazione di riferimento per questa modalità.

**Configurazioni senza suffisso `for_SLM`**
I file `topology.json` e `simulation_parameters.json` sono destinati alle modalità di reasoning che prevedono una configurazione flessibile dei parametri, ovvero `Dumb` e `Smart`, e alle modalità basate su Deep Q-Network (DQN).
In particolare, le modalità DQN utilizzano modelli addestrati facendo riferimento alla topologia e ai parametri di simulazione definiti in questa versione dei file. Di conseguenza, l'utilizzo di configurazioni differenti da quelle di riferimento potrebbe compromettere la coerenza del comportamento degli agenti addestrati.

**Selezione della configurazione**
Per impostazione predefinita, l'applicazione carica i file presenti in `data/input/config` denominati:
- `analysis_parameters.json`;
- `topology.json`;
- `simulation_parameters.json`.
Per utilizzare una configurazione differente, è sufficiente rinominare opportunamente i file desiderati prima dell'avvio dell'applicazione, in modo che assumano i nomi attesi dall'applicazione.
La scelta deve essere effettuata tenendo conto della modalità di reasoning che si intende selezionare:

| Modalità di reasoning | Vincoli di compatibilità |
|---|---|
| `Dumb` | Configurazione liberamente modificabile, nel rispetto dei vincoli strutturali. |
| `Smart` | Configurazione liberamente modificabile, nel rispetto dei vincoli strutturali. |
| `Traffic` | Goals e parametri di simulazione coerenti con quelli utilizzati durante la specializzazione; nodi e collegamenti modificabili. |
| `DQN` | Goals e parametri di simulazione coerenti con quelli utilizzati durante l'addestramento; nodi e collegamenti modificabili. |

In sintesi, `Dumb` e `Smart` consentono di sperimentare con configurazioni generiche e liberamente personalizzabili. `Traffic_SLM` e DQN, invece, sono modalità specializzate per problemi specifici: per mantenere la coerenza del comportamento dei modelli, è necessario preservare i goals e i parametri di simulazione di riferimento, senza che ciò implichi l'obbligo di mantenere invariata la struttura dei nodi e dei collegamenti della rete.


## `topology.json`

Il file `topology.json` definisce la struttura della rete su cui opera il prototipo FMAR. Contiene le informazioni identificative della rete, i suoi obiettivi (*goals*), i nodi che la compongono e i collegamenti tra di essi.

### Struttura attesa
Il file deve contenere un dizionario con la seguente struttura:

```json
{
    "network_id": "string",
    "network_name": "string",
    "network_description": "string",
    "network_goals": [
        {
            "goal_id": "string",
            "description": "string"
        }
    ],
    "nodes": [
        {
            "node_id": "string",
            "node_name": "string",
            "node_goals": [
                "string"
            ]
        }
    ],
    "links": [
        {
            "link_id": "string",
            "source": "string",
            "target": "string"
        }
    ]
}
```

### Descrizione dei campi
| Campo | Descrizione |
|---|---|
| `network_id` | Identificativo univoco della rete. |
| `network_name` | Nome assegnato alla rete. |
| `network_description` | Descrizione generale della rete. |
| `network_goals` | Lista degli obiettivi che caratterizzano la rete. |
| `goal_id` | Identificativo dell'obiettivo. |
| `description` | Descrizione dell'obiettivo. |
| `nodes` | Lista dei nodi che compongono la rete. |
| `node_id` | Identificativo del nodo. |
| `node_name` | Nome assegnato al nodo. |
| `node_goals` | Lista degli identificativi degli obiettivi associati al nodo. |
| `links` | Lista dei collegamenti tra i nodi. |
| `link_id` | Identificativo del collegamento. |
| `source` | Identificativo del nodo sorgente del collegamento. |
| `target` | Identificativo del nodo destinazione del collegamento. |

### Vincoli sui dati
Il file deve rispettare i seguenti requisiti:
- `network_id`, `network_name` e `network_description` devono essere stringhe non vuote.
- `network_goals` deve essere una lista non vuota di dizionari.
- Ogni elemento di `network_goals` deve contenere:
  - `goal_id`: stringa non vuota;
  - `description`: stringa non vuota.
- `nodes` deve essere una lista di dizionari. Ogni nodo deve contenere:
  - `node_id`: stringa non vuota;
  - `node_name`: stringa non vuota;
  - `node_goals`: lista non vuota di stringhe non vuote.
- `links` deve essere una lista di dizionari. Ogni collegamento deve contenere:
  - `link_id`: stringa non vuota;
  - `source`: stringa non vuota;
  - `target`: stringa non vuota.

Devono inoltre essere rispettati i seguenti vincoli di coerenza:
- Ogni `node_id` deve essere univoco all'interno della lista dei nodi.
- Ogni `link_id` deve essere univoco all'interno della lista dei collegamenti.
- Ogni `goal_id` deve essere univoco all'interno della lista degli obiettivi.
- I valori di `source` e `target` devono corrispondere a identificativi di nodi effettivamente presenti nella lista `nodes`.
- `source` e `target` non possono coincidere: un collegamento non può quindi avere lo stesso nodo come sorgente e destinazione.
- Ogni elemento di `node_goals` deve corrispondere a un `goal_id` effettivamente presente nella lista `network_goals`.

## `simulation_parameters.json`
Il file `simulation_parameters.json` definisce i parametri che caratterizzano il comportamento della simulazione.
In particolare, distingue tra:
- **Measured parameters**: grandezze osservate dai nodi e utilizzate per descrivere lo stato della rete e individuare eventuali condizioni anomale.
- **Manipulated parameters**: grandezze che possono essere modificate dagli agenti attraverso gli insight generati durante il processo di reasoning.

### Struttura attesa
Il file deve contenere un dizionario con due chiavi principali:

```json
{
    "measured_parameters": [
        {
            "name": "string",
            "description": "string",
            "unit": "string",
            "min": 1,
            "max": 100,
            "weight": 10
        }
    ],
    "manipulated_parameters": [
        {
            "name": "string",
            "description": "string",
            "unit": "string",
            "min": 1,
            "max": 100,
            "delta": 1
        }
    ]
}
```
I valori dei parametri sono esemplificativi.

### Measured parameters
Ogni elemento della lista `measured_parameters` descrive un parametro osservato durante la simulazione.
| Campo | Descrizione |
|---|---|
| `name` | Nome del parametro misurato. |
| `description` | Descrizione del parametro e del suo significato. |
| `unit` | Unità di misura. |
| `min` | Valore minimo ammesso. |
| `max` | Valore massimo ammesso. |
| `weight` | Peso associato al parametro. |


Ogni elemento deve rispettare i seguenti vincoli:
- `name`, `description` e `unit` devono essere stringhe non vuote.
- `min`, `max` e `weight` devono essere valori numerici.
- `min` e `max` devono essere strettamente positivi.
- Deve valere `min < max`.
- `weight` deve essere strettamente positivo.

La lista `measured_parameters` deve essere non vuota.

### Manipulated parameters
Ogni elemento della lista `manipulated_parameters` descrive un parametro che può essere modificato dagli agenti attraverso gli insight.

| Campo | Descrizione |
|---|---|
| `name` | Nome del parametro manipolabile. |
| `description` | Descrizione del parametro e del suo significato. |
| `unit` | Unità di misura. |
| `min` | Valore minimo ammesso. |
| `max` | Valore massimo ammesso. |
| `delta` | Soglia percentuale utilizzata nel confronto tra valori del parametro. |

Ogni elemento deve rispettare i seguenti vincoli:
- `name`, `description` e `unit` devono essere stringhe non vuote.
- `min`, `max` e `delta` devono essere valori numerici.
- `min` e `max` devono essere strettamente positivi.
- Deve valere `min < max`.
- `delta` deve essere strettamente maggiore di 0 e minore o uguale a 100.

Anche la lista `manipulated_parameters` deve essere non vuota.


## `analysis_parameters.json`
Il file `analysis_parameters.json` definisce i parametri che regolano i processi di analisi della conoscenza, validazione collaborativa e gestione della fiducia (*trust management*).

### Struttura attesa
Il file deve contenere un dizionario con la seguente struttura:

```json
{
    "measured_parameters_analysis": {
        "k_NN": 1,
        "max_distance": 1.0
    },
    "TTL": 1,
    "audit_parameters": {
        "damage_score": 1,
        "threshold": 50,
        "merit_score": 1
    }
}
```
I valori dei parametri sono esemplificativi.

### Analisi dei parametri misurati
La chiave `measured_parameters_analysis` contiene i parametri utilizzati per la ricerca di conoscenze locali simili allo scenario corrente, attraverso il metodo k-Nearest Neighbors (k-NN).

| Campo | Descrizione |
|---|---|
| `k_NN` | Numero di vicini da considerare durante la ricerca k-NN. |
| `max_distance` | Distanza massima ammessa per considerare una conoscenza locale sufficientemente simile allo scenario analizzato. |

Vincoli:
- `k_NN` deve essere un intero strettamente positivo.
- `max_distance` deve essere un numero strettamente positivo.

### TTL
Il campo `TTL` definisce il valore iniziale del *Time To Live* utilizzato per controllare la propagazione delle richieste di validazione collaborativa tra i nodi.
Vincoli:
- `TTL` deve essere un intero strettamente positivo.

### Parametri di Audit e Trust Management
La chiave `audit_parameters` contiene i parametri utilizzati dall'Audit per aggiornare e interpretare il livello di fiducia associato ai nodi.

| Campo | Descrizione |
|---|---|
| `damage_score` | Penalità applicata al trust score di un nodo in seguito a comportamenti considerati negativi. |
| `threshold` | Soglia utilizzata per classificare un nodo come benevolo o malevolo in base al suo trust score. |
| `merit_score` | Incremento applicato al trust score di un nodo in seguito a comportamenti considerati positivi. |

Vincoli:
- `damage_score` deve essere un intero compreso tra 0 e 100, estremi inclusi.
- `threshold` deve essere un intero compreso tra 0 e 100, estremi inclusi.
- `merit_score` deve essere un intero compreso tra 0 e 100, estremi inclusi.

A differenza dei parametri che devono essere strettamente positivi, questi tre valori possono anche essere pari a zero.

# Configurazione della valutazione dei modelli

La directory `data/input/evaluation` contiene i file utilizzati dall'utility evaluate_model.py. Il file config.json, contenuto in tale directory, definisce lo scenario utilizzato per testare le capacità di generazione e valutazione degli insight da parte dei modelli linguistici.

Il file deve contenere un dizionario con due chiavi principali:

{
    "scenario_description": "Descrizione testuale dello scenario da analizzare.",
    "measured_parameters": {
        "nome_parametro_1": 10.0,
        "nome_parametro_2": 20.0
    }
}
I nomi e valori dei parametri sono esemplificativi.

È possibile creare scenari personalizzati, purché la struttura del JSON sia rispettata e i nomi e i valori dei parametri misurati siano coerenti con la configurazione di simulazione utilizzata.
In particolare, al momento di esecuzione dello script evaluate_model:
- i parametri misurati presenti nello scenario devono essere coerenti con quelli definiti in measured_parameters all'interno di simulation_parameters.json in data/input/config,
- la descrizione dello scenario deve essere coerente con il dominio applicativo, descritto all'interno di topology.json in data/input/congig.

Il file config.json distribuito con il progetto è stato predisposto facendo riferimento alla configurazione del dominio Traffic_SLM. Deve quindi essere utilizzato avendo prima settato i seguenti file come file di configurazione:
- topology_for_SLM.json;
- simulation_parameters_for_SLM.json.

