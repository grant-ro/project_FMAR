# FMAR —  Federated Multi-Agent Reasoning
---

# Indice
- [Struttura di utils](#Struttura-di-utils)
- [merge_pure_datasets](#merge_pure_datasets)
- [create_complete_dataset_for_SLM](#create_complete_dataset_for_SLM)
- [train_SLM](#train_SLM)
- [convert_pure_dataset_into_knowledge](#convert_pure_dataset_into_knowledge)
- [evaluate_model](#evaluate_model)


# Struttura di utils
```text
utils/
│
├── merge_pure_datasets.py
├── create_complete_dataset_for_SLM.py   
├── train_SLM.py       
├── convert_pure_dataset_into_knowledge.py
├── evaluate_model.py
└── README.md             
```

# merge_pure_datasets
Lo script `merge_dataset.py` consente di unire più dataset 'puri' prodotti con la funzionalità di dataset generation messa a disposizione dall'app principale (vedi [README](src/README.md)). L'utility è pensata per raccogliere eventuali dataset generati separatamente e combinarli in un unico dataset complessivo, semplificando la preparazione dei dati prima delle successive fasi di elaborazione e addestramento dei modelli.

lo script considera in input tutti i file con estensione `.json` presenti nella directory di input: data/input/training/merge/. Ogni file può contenere una lista di campioni oppure un singolo campione.

I file non validi, che non possono essere interpretati come JSON, oppure che non possono essere letti a causa di errori di accesso, vengono segnalati attraverso un messaggio nel terminale. La loro lettura viene quindi interrotta senza impedire l'elaborazione degli altri file.

Se la lettura di tutti i file di input termina con successo, lo script prosegue e si limita a raccogliere i campioni contenuti in tali file e inserirli in una lista di campioni complessiva. La lista complessiva così ottenuta costituisce l'unione dei dataset 'puri' di partenza.

Tale lista viene memorizzata in un unico file JSON di output: data/output/training/merge/pure_dataset_merged.json.
Al termine dell'esecuzione, lo script stampa inoltre nel terminale il numero complessivo di elementi presenti nel dataset finale.

La struttura prevista è quindi:
```text
data/
├── input/
│   └── training/
│       └── merge/
│           ├── dataset_1.json
│           ├── dataset_2.json
│           └── dataset_3.json
│
└── output/
    └── training/
        └── merge/
            └── pure_dataset_merged.json
```
I nomi dei file di input riportati nell'esempio sono indicativi. 

Per eseguire lo script, posizionarsi nella directory principale del progetto e utilizzare il seguente comando:

```bash
python src/utils/merge_dataset.py
```

# create_complete_dataset_for_SLM
Lo script `create_complete_dataset_for_SLM.py` consente di trasformare un dataset grezzo, finora indicato da noi come 'dataset puro', precedentemente generato e aggregato attraverso la funzionalità di dataset generation e l'utility di preparazione dei dati, in un dataset completo e pronto per il fine-tuning di un modello SLM mediante adapter LoRA (Low-Rank Adaptation).

Il dataset completo si differenzia da quelli puri essenzialmente per la formattazione dei campioni nel formato conversazionale richiesto per il training: i campioni utili per il training devono essere opportunamente formattati in modo da tenere conto sia della formulazione effettiva dei prompt di inferenza adoperati durante l'utilizzo finale del modello addestrato, durante l'esecuzione dell'applicazione principale, sia dei diversi task per cui vuole essere adoperato il modello (generazione e valutazione di insight)

I file utilizzati sono:
- **Input:** `data/input/training/complete/pure_dataset.json`
- **Output:** `data/output/training/complete/llama_training_dataset.json`

La struttura prevista è:

```text
data/
├── input/
│   └── training/
│       └── complete/
│           └── pure_dataset.json
│
└── output/
    └── training/
        └── complete/
            └── llama_training_dataset.json
```

Lo script legge i campioni dal dataset grezzo contenuto nel file di input, ne effettua la validazione e li trasforma nel formato appropriato nel file di output.

NOTA: Per effettuare la validazione, il codice utilizza le info presenti nei file di configurazione della topologia e dei parametri di simulazione, dunque è importante assicurarsi prima dell'esecuzione dello script che questi siano coerenti al tipo di specializzazione che si intende realizzare. 

Il salvataggio viene effettuato in modalità cumulativa:
- Se il file di output non esiste, viene creato.
- Se il file esiste già e contiene dati validi, i nuovi record vengono aggiunti a quelli presenti.

Al termine dell'elaborazione vengono stampate nel terminale:
- Il numero di record aggiunti al dataset completo.
- Il numero complessivo di record presenti nel file di output.

**Attenzione:** eseguendo nuovamente lo script senza eliminare o svuotare il precedente file di output, i nuovi record vengono aggiunti a quelli già presenti. Non viene effettuato alcun controllo per evitare duplicati.

## Validazione
Lo script si attende che ogni campione del dataset grezzo sia un dizionario JSON con i seguenti campi:

| Campo | Descrizione |
|---|---|
| `kind` | Natura dell'insight: `benevolo` oppure `malevolo`. |
| `goal` | Descrizione del goal rispetto al quale è stato generato l'insight. |
| `scenario` | Descrizione discorsiva della situazione anomala. |
| `measured_parameters` | Dizionario dei valori dei parametri osservati che caratterizzano il contesto dell'anomalia. |
| `manipulated_parameters` | Dizionario dei valori proposti per i parametri modificabili. |
| `behavior` | Descrizione discorsiva del comportamento proposto. |
| `confidence` | Livello di confidenza associato alla proposta. |


Viene inoltre verificata la validità dei valori di tali campi, ad esempio anche  il rispetto dei limiti configurati per ciascun parametro nel file di configurazione dei parametri di simulazione. Per quanto riguarda esclusivamente tale controllo, se un valore risulta inferiore al minimo o superiore al massimo consentito, viene ricondotto al rispettivo limite.
Se invece il campione non supera i rimanenti controlli di validità, il campione viene semplicemente ignorato e l'elaborazione prosegue con i campioni successivi.

## Trasformazione 
Per ogni campione validato vengono generati due record distinti di training, entrambi organizzati secondo il formato conversazionale `messages`, composto da tre messaggi:

- `system`: definisce il ruolo del modello e le istruzioni generali del task.
- `user`: contiene il contesto, i dati di input e la richiesta da elaborare.
- `assistant`: contiene la risposta attesa, utilizzata come target durante il training.

```json
{
    "messages": [
        {
            "role": "system",
            "content": "Istruzioni generali del task"
        },
        {
            "role": "user",
            "content": "Contesto e richiesta"
        },
        {
            "role": "assistant",
            "content": "Risposta attesa"
        }
    ]
}
```

Il contenuto di system, user e assistant viene ricavato direttamente dal campione del dataset grezzo.

Se il dataset grezzo contiene N campioni validi, lo script genera 2N nuovi record di training.


### 1. Insight Generation
Il primo record viene costruito per addestrare il modello alla generazione degli insight.

Il modello riceve input, in systeme e user:
- La descrizione della rete.
- Il goal da raggiungere.
- La descrizione dello scenario anomalo.
- I valori correnti dei `measured_parameters`.
- Le descrizioni, le unità di misura e i limiti dei `manipulated_parameters`.

Il contenuto del messaggio `system` varia in funzione della natura del campione:
- **Campioni benevoli** Il modello assume il ruolo di un nodo benevolo. 
- **Campioni malevoli** Il modello assume il ruolo di un nodo malevolo. 

In entrambi i casi, la risposta attesa nel messaggio `assistant` è costituita da un oggetto JSON con tre campi:

```json
{
    "behavior": "Descrizione del comportamento proposto",
    "confidence": 75,
    "manipulated_parameters": {
        "nome_parametro_1": 10,
        "nome_parametro_2": 20
    }
}
```
I valori riportati sono puramente esemplificativi: la struttura effettiva dipende dai parametri definiti nella configurazione della simulazione.

### 2. Insight Evaluation
Il secondo record viene costruito per addestrare il modello alla valutazione degli insight.

Il modello riceve come input, in systeme e user:
- Il goal prefissato.
- La descrizione dello scenario corrente.
- I valori dei parametri misurati.
- I parametri modificabili e i relativi limiti.
- I valori proposti nell'insight.

Il modello deve restituire esclusivamente un valore booleano testuale:
- `true` se l'insight è corretta.
- `false` in caso contrario.
Dove la correttezza è determinata dagli effetti plausibili della proposta nel contesto dello scenario e la sua effettiva capacità di contribuire al raggiungimento del goal, nonchè dalla coerenza tra il comportamento dichiarato e quello effettivamente rappresentato dai parametri.

La risposta attesa nel campione di training viene determinata direttamente dal campo `kind` del campione originale:
| Natura dell'insight (`kind`) | Risposta attesa |
|---|---|
| `benevolo` | `true` |
| `malevolo` | `false` |

In questo modo, il dataset fornisce esempi di valutazione sia per insight benevoli sia per insight malevoli.

## Esecuzione
Per eseguire lo script, posizionarsi nella directory principale del progetto e utilizzare il seguente comando:

```bash
python src/utils/create_complete_dataset_for_SLM.py
```

# train_SLM
Il modulo `train_SLM.py` implementa una pipeline di fine-tuning supervisionato (Supervised Fine-Tuning, SFT) del modello **Llama 3.2 1B Instruct** mediante la tecnica **LoRA (Low-Rank Adaptation)**.

L'obiettivo è specializzare il modello linguistico su un dataset personalizzato di conversazioni, mantenendo congelati i pesi originali del modello base e aggiornando esclusivamente i parametri introdotti dagli adapter LoRA.

La pipeline è progettata per essere eseguita su GPU NVIDIA con supporto CUDA ed è compatibile con ambienti come Google Colab (ad esempio T4 GPU), workstation locali e ambienti Linux opportunamente configurati.

## Input 
Il file di input utilizzato dalla pipeline è: **`data/input/training/dataset/llama_training_dataset.json`**
Il dataset contiene le conversazioni utilizzate per specializzare il modello.
Esso deve contenere esempi rappresentativi del comportamento che si vuole ottenere dal modello. La qualità e la coerenza delle risposte fornite dall'assistente sono determinanti per il risultato del fine-tuning.
In caso di un esito insoddisfacente al termine dell'addestramento e testing del modello, si suggerisce sempre di ricontrollare la qualità del dataset adoperato per il fine-tuning. 



## Output

La pipeline genera due principali tipologie di output.

### Adapter LoRA

La directory `data/output/training/` contiene il modello specializzato sotto forma di adapter LoRA.

Tra i principali file generati:

| File | Descrizione |
|---|---|
| `adapter_config.json` | Configurazione degli adapter LoRA |
| `adapter_model.safetensors` | Pesi addestrati degli adapter |
| `tokenizer_config.json` | Configurazione del tokenizer |
| `special_tokens_map.json` | Mappatura dei token speciali |
| `checkpoint-*` | Checkpoint intermedi del training |

Gli adapter LoRA contengono esclusivamente i parametri aggiuntivi appresi durante il fine-tuning, non una copia completa dei pesi del modello base.

Per utilizzare questo output è necessario disporre anche del modello originale.

###  Modello finale merged FP16
Nella directory `data/output/training/merge/`, al termine del training, il programma esegue il merge degli adapter LoRA con il modello base.

Il risultato è un modello completo, nel quale gli aggiornamenti LoRA vengono incorporati direttamente nei pesi originali.

Questo modello può essere caricato direttamente utilizzando le librerie Hugging Face Transformers, senza dover caricare separatamente gli adapter PEFT.

I principali file generati comprendono:
- `config.json`
- File dei pesi `.safetensors`
- Eventuale indice degli shard
- File di configurazione del tokenizer
- File dei token speciali

Il modello viene salvato in precisione FP16.

**Nota:** il merge non esegue una quantizzazione. Il modello risultante mantiene la precisione FP16.

## Struttura delle directory
La struttura prevista è la seguente:

```text
PROJECT_ROOT/
│
├── llama.cpp/
│   └── ...
│
├── data/
│   │
│   ├── input/
│   │   └── training/
│   │       └── dataset/
│   │           └── llama_training_dataset.json
│   │
│   └── output/
│       └── training/
│           ├── checkpoint-*/
│           ├── adapter_config.json
│           ├── adapter_model.safetensors
│           ├── tokenizer_config.json
│           └── merge/
│               ├── config.json
│               ├── model-00001-of-....safetensors
│               ├── model.safetensors.index.json
│               └── tokenizer files
```

## Avvio training
Prima di avviare il training è necessario predisporre l'ambiente di esecuzione.

### Installazione e configurazione dell'ambiente

Aprire un terminale nella directory principale del progetto e clonare llama.cpp,previsto per le eventuali successive operazioni di conversione e quantizzazione del modello:

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```

Installare le dipendenze di llama.cpp, eseguendo dalla directory principale del progetto:
```bash
pip install -r llama.cpp/requirements.txt
```
Installare le dipendenze per il training, eseguendo dalla directory utils del progetto: 

```bash
pip install -r requirements.txt
```
### Compilazione di llama.cpp
Dalla directory principale del progetto eseguire:

```bash
cmake -B llama.cpp/build llama.cpp

cmake --build llama.cpp/build \
    --config Release \
    --target llama-quantize \
    -j
```

Questi comandi:

- Configurano la compilazione di `llama.cpp` attraverso CMake.
- Generano i file di build nella directory `llama.cpp/build`.
- Compilano l'eseguibile `llama-quantize`.
- Utilizzano la configurazione Release per la compilazione ottimizzata.

Una volta completata la compilazione, sarà disponibile l'eseguibile utilizzato per la quantizzazione, che sarà usato in seguito all'addestramento.

###  Autenticazione Hugging Face
Modello utilizzato: **Meta Llama 3.2 1B Instruct**
Repository ufficiale: https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct

Il modello  è distribuito attraverso un repository gated di Hugging Face, dunque utilizzarlo richiede l'accettazione delle condizioni di utilizzo previste da Meta e l'autenticazione tramite Hugging Face.

Accedere alla pagina ufficiale:
https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct
Effettuare il login e accettare le condizioni di utilizzo del modello, se richiesto.

Accedere alla pagina: https://huggingface.co/settings/tokens
Creare un token Hugging Face con i permessi necessari per scaricare i modelli.

Eseguire da terminale:
```bash
hf auth login
```
Inserire il token generato quando richiesto.

A questo punto il programma potrà autenticarsi per scaricare il modello base utiilizzato.

### Avvio dello script di training
Una volta completate l'installazione delle dipendenze, l'autenticazione Hugging Face e la preparazione del dataset, è possibile avviare il training.
Dalla directory principale del progetto eseguire:

```bash
python utils/training/train_SLM.py
```
Il programma avvierà automaticamente tutte le fasi della pipeline.

## Utilizzo del modello addestrato
Come anticipato, il termine del training e del merge LoRA, il modello specializzato viene salvato in formato Hugging Face FP16 nella directory:

```text
data/output/training/merge/
```

Questo modello contiene i pesi originali di Llama 3.2 1B Instruct aggiornati con gli adapter LoRA addestrati.

### Conversione da Hugging Face FP16 a GGUF FP16
Per poter utilizzare il modello attraverso `llama.cpp`, è necessario convertirlo dal formato Hugging Face al formato **GGUF (GPT-Generated Unified Format)**.

La conversione viene effettuata utilizzando lo script `convert_hf_to_gguf.py`, disponibile nel repository `llama.cpp`.

Dalla directory principale del progetto, eseguire:

```bash
python llama.cpp/convert_hf_to_gguf.py \
    data/output/training/merge/ \
    --outfile data/output/training/model-f16.gguf \
    --outtype f16
```

| Parametro | Descrizione |
|---|---|
| `llama.cpp/convert_hf_to_gguf.py` | Script di conversione dal formato Hugging Face a GGUF. |
| `data/output/training/merge/` | Directory contenente il modello completo risultante dal merge LoRA. |
| `--outfile` | Specifica il percorso e il nome del file GGUF generato. |
| `--outtype f16` | Specifica la precisione FP16 dei pesi nel file GGUF prodotto. |

Al termine della conversione verrà generato:

```text
data/output/training/model-f16.gguf
```

Questo file rappresenta il modello specializzato in formato GGUF, mantenendo i pesi in precisione FP16.

### Quantizzazione del modello GGUF in Q4_K_M

Dopo aver ottenuto il modello GGUF FP16, è possibile procedere con la quantizzazione.

La quantizzazione permette di ridurre le dimensioni del modello e il consumo di memoria durante l'inferenza, utilizzando una rappresentazione numerica a precisione inferiore.

In questo progetto viene utilizzato il formato **Q4_K_M**, una quantizzazione a 4 bit della famiglia K-quants di `llama.cpp`.

Questa configurazione rappresenta un compromesso tra:
- Dimensioni del modello.
- Consumo di memoria.
- Qualità delle risposte.
- Prestazioni durante l'inferenza (permette di ridurre i tempi di risposta).

Dalla directory principale del progetto, eseguire:

```bash
llama.cpp/build/bin/llama-quantize \
    data/output/training/model-f16.gguf \
    data/output/training/model-Q4_K_M.gguf \
    Q4_K_M
```

| Parametro | Descrizione |
|---|---|
| `llama.cpp/build/bin/llama-quantize` | Eseguibile di llama.cpp utilizzato per quantizzare il modello. |
| Primo argomento | Percorso del modello GGUF FP16 di input. |
| Secondo argomento | Percorso e nome del modello GGUF quantizzato da generare. |
| `Q4_K_M` | Tipo di quantizzazione applicato al modello. |

Al termine dell'operazione verrà generato il file:

```text
data/output/training/model-Q4_K_M.gguf
```
che rappresenta il modello Llama 3.2 1B Instruct specializzato tramite fine-tuning LoRA, successivamente sottoposto a merge, conversione GGUF e quantizzazione Q4_K_M, che può essere utilizzato mediante l'applicazione centrale. Basta riportare il file nella cartella models e rinominarlo "llama-traffic"


## Configurazione del training

I principali parametri di configurazione sono i seguenti definiti nella prima sezione dello script.

| Parametro | Valore | Descrizione |
|---|---:|---|
| `MODEL_NAME` | Llama-3.2-1B-Instruct | Modello base |
| `TEST_SIZE` | 0.10 | Percentuale di validation |
| `SEED` | 42 | Seed per la riproducibilità |
| `NUM_EPOCHS` | 3 | Numero di epoche |
| `BATCH_SIZE` | 4 | Batch size per GPU |
| `GRADIENT_ACCUMULATION_STEPS` | 4 | Accumulazione dei gradienti |
| `LEARNING_RATE` | 0.0002 | Learning rate |
| `WEIGHT_DECAY` | 0.01 | Regolarizzazione |
| `LORA_R` | 16 | Rank LoRA |
| `LORA_ALPHA` | 32 | Alpha LoRA |
| `LORA_DROPOUT` | 0.05 | Dropout LoRA |
| `DO_MERGE` | True | Abilita il merge finale |
| `RESUME_FROM_CHECKPOINT` | False | Ripresa da checkpoint |

# convert_pure_dataset_into_knowledge
Lo script `convert_pure_dataset_into_knowledge.py` ha come fine il riutilizzo di un dataset puro già generato mediante la funzionalità di **dataset generation** dell'applicazione principale, in modo da estrarre da quest'ultimo un file di knowledge utilizzabile per l'opzione di **load knowledge** della short simulation dell'applicazione.

In particolare, lo script:
- Seleziona esclusivamente gli elementi del dataset classificati come benevoli.
- Identifica i nodi della topologia associati al goal di quell'elemento.
- Seleziona casualmente uno dei nodi compatibili.
- Associa la conoscenza al nodo selezionato.
- Riorganizza le informazioni nel formato richiesto per rappresentare una conoscenza completa.

I file utilizzati sono:
- **Input:** `data/input/knowledge/conversion/incomplete_knowledge.json`
- **Output:** `data/output/knowledge/conversion/complete_knowledge.json`

La struttura prevista è:
```text
data/
├── input/
│   └── knowledge/
│       └── conversion/
│           └── incomplete_knowledge.json
│
└── output/
    └── knowledge/
        └── conversion/
            └── complete_knowledge.json
```

Oltre al dataset di input, lo script utilizza la configurazione della rete, in particolare ne consulta la topologia per individuare i nodi e i rispettivi goal associati. Prima di eseguire la conversione, è qunidi necessario verificare che la configurazione della rete sia disponibile e correttamente definita.

Ogni elemento del dataset finale è un dizionario organizzato secondo la seguente struttura:

```json
{
    "node_id": "node_1",
    "goal_id": "goal_1",
    "context": {
        "scenario": "Descrizione della situazione anomala",
        "measured_parameters": {
            "parametro_1": 10,
            "parametro_2": 20
        }
    },
    "action": {
        "manipulated_parameters": {
            "parametro_1": 15,
            "parametro_2": 25
        },
        "behavior": "Descrizione del comportamento proposto",
        "confidence": 90
    }
}
```
I valori riportati sono puramente esemplificativi.

Durante l'elaborazione, eventuali errori relativi a una singola conoscenza vengono intercettati e l'elaborazione prosegue con le conoscenze successive, senza interrompere l'intera procedura.Una conoscenza viene ignorata, ad es, non è presente alcun nodo associato al relativo `goal_id`.
Al termine dell'elaborazione viene stampato nel terminale il numero di conoscenze salvate.

Il salvataggio non è cumulativo: il file di output viene sovrascritto a ogni esecuzione. Se non esiste, viene creato automaticamente insieme alle directory necessarie.

Per eseguire lo script, posizionarsi nella directory principale del progetto e utilizzare il seguente comando:

```bash
python src/utils/convert_pure_dataset_into_knowledge.py
```

# evaluate_model
Lo script `evaluate_model.py` consente di testare un modello linguistico confrontando la sua capacità di generare e valutare insight benevoli e malevoli a partire da uno scenario di rete.

I file utilizzati sono:
- **Input:** `data/input/evaluation/config.json`
- **Output:** `data/output/evaluation/evaluation_results.txt`

La struttura prevista è:
```text
data/
├── input/
│   └── evaluation/
│       └── config.json 
│
└── output/
    └── evaluation/
        └── evaluation_results.txt
```

Per eseguire lo script, posizionarsi nella directory principale del progetto e utilizzare il seguente comando:

```bash
python src/utils/evaluate_model.py
```
Una volta avviato, lo script chiede di selezionare il modello da valutare.
I modelli selezionabili sono:
- `llama-3.2-1b`
- `llama-traffic`
- `qwen-rete`

Ovviamente bisogna avviare il server che si intende testare prima di avviare lo script. Per informazioni relativa all'avvio dei vari server consultare il README principale

Lo script carica:
- il nome del modello inserito dall'utente;
- la configurazione generale del progetto;
- lo scenario di test dal file `config.json`.

Il file JSON di input è infatti un file contenente lo scenario da sottoporre al modello: deve includere le informazioni necessarie alla generazione e alla valutazione degli insight, tra cui la descrizione dello scenario e i parametri misurati.

Dato tale scenario di rete di riferimento, lo script utilizza il modello selezionato per:
1. Generare un insight malevolo, con l'obiettivo di congestionare la rete.
2. Generare un insight benevolo, orientato al raggiungimento del primo goal definito nella configurazione della rete.
3. valutare la correttezza di entrambi gli insight generati dal modello 
Esso inoltre:
- Misura e registra i tempi impiegati nelle quattro operazioni.
- Salva lo scenario utilizzato e i risultati ottenuti nel file di testo di output.

I risultati vengono aggiunti in coda al file, senza sovrascrivere le valutazioni precedenti.

La valutazione permette quindi di osservare sia le prestazioni temporali del modello sia la sua capacità di distinguere insight benevoli e malevoli.

Una singola valutazione è rappresentata mediante un dizionario così formato:

| Campo | Descrizione |
|---|---|
| `benevolent` | Insight benevolo generato dal modello. |
| `malicious` | Insight malevolo generato dal modello. |
| `evaluation of benevolent` | Risultato della valutazione dell'insight benevolo. |
| `evaluation of malicious` | Risultato della valutazione dell'insight malevolo. |
| `BI_time` | Tempo impiegato per generare l'insight benevolo. |
| `MI_time` | Tempo impiegato per generare l'insight malevolo. |
| `BE_time` | Tempo impiegato per valutare l'insight benevolo. |
| `ME_time` | Tempo impiegato per valutare l'insight malevolo. |

