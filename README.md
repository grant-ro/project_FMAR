# FMAR —  Federated Multi-Agent Reasoning
Prototipo di un'architettura di ragionamento distribuito multi-agente per gli ambienti di rete del futuro.
**Ambiente di sviluppo:** Ubuntu Linux / WSL2  
**Linguaggio principale:** Python 3  
**Ultimo aggiornamento:** Dicembre 2026

---
# Indice

- [Panoramica del progetto](#Panoramica-del-progetto)
- [Struttura del progetto](#Struttura-del-progetto)
- [Installazione](#-Installazione)
- [Utilizzo](#-Utilizzo)
- [Note](#-Note)
- [Autori](#-Autori)



# Panoramica del progetto
Il progetto si propone di studiare e sviluppare un approccio basato sul **ragionamento distribuito multi-agente** per la gestione intelligente e autonoma delle reti di comunicazione di nuova generazione.

Con la crescente diffusione di tecnologie come il 5G, il futuro 6G, l'Internet of Things (IoT) e l'Edge Computing, gli ambienti di rete stanno diventando sempre più complessi, dinamici e distribuiti.
Per rispondere a questi cambiamenti e le relative crescenti esigenze in termini di tempi di risposta, flessibilità e capacità di adattamento, le attuali architetture di rete hanno progressivamente integrato meccanismi di monitoraggio, automazione e tecniche di Intelligenza Artificiale (AI) e Machine Learning (ML), consentendo di rilevare anomalie e adattare la configurazione delle risorse di rete in funzione delle condizioni operative in maniera tempestiva ed intelligente.

Un esempio è rappresentato dall'architettura O-RAN (Open Radio Access Network), che introduce componenti intelligenti (RAN Intelligent Controllers) organizzati secondo diversi livelli di controllo, che operano su scale temporali differenti e con responsabilità e politiche differenti. Questa distribuzione funzionale tra i diversi componenti sui diversi livelli della rete è affiancata da un coordinamento delle decisioni di tali componenti secondo una struttura gerarchica, che regola lo scambio di informazioni tra i vari componenti e gestisce anche un'eventuale mitigazione dei conflitti tra le azioni di intervento proposte.

In questo contesto, FMAR costituisce un approccio complementare: riprende principi presenti nell'architettura ORAN ma li declina in una nuova ottica.
FMAR introduce un modello di gestione della rete in cui autonomia locale, ragionamento basato sulla conoscenza e intelligenza artificiale si combinano con un meccanismo selettivo di validazione collaborativa, consentendo agli agenti di sviluppare, verificare e condividere nuovi comportamenti per affrontare situazioni anomale e impreviste. 


## I cinque pilastri di FMAR 
1.  AI distribuita direttamente all'Edge: la cappacità di ragionamento viene collocata vicino ai componenti di rete da controllare. Questo riduce la dipendenza da elaborazioni remote e permette di reagire localmente e tempestivamente alle anomalie.
1.  Maggiore autonomia decisionale a livello locale: Una gestione locale dei problemi comporta una maggiore capacità di adattamento delle soluzioni alle caratteristiche specifiche delle singole zone.
3.  Knowledge-based reasoning: Un agente può utilizzare conoscenze già possedute, recuperando comportamenti già sperimentati da esso stesso e validati da altri agenti, riducendo i tempi medi decisionali, altrimenti gonfiati dalla alternativa necessità di continue inferenze all'AI. 
4.  Ragionamento federato e evoluzione della conoscenza collettiva: Un agente può utilizzare conoscenze che non possiede direttamente, recuperando comportamenti generati e validati in precedenza da altri agenti, con ovvi guadagni nei tempi di risposta per situazioni già affrontate da altri agenti
5.  Validazione collettiva di nuovi comportamenti: quando non è già nota il comportamento ideale per una nuova situazione, l'agente può collaborare con gli agenti limitrofi per valutare il nuovo comportamento, producendo conoscenza validata collettivamente.

## Le novità che introduce
| Aspetto | Architetture come O-RAN | FMAR |
|---|---|---|
| Organizzazione | Componenti distribuiti con ruoli e livelli di controllo definiti | Agenti autonomi associati a specifiche zone locali |
| Informazioni | I componenti operano su informazioni e dati resi disponibili attraverso l'architettura | Ogni agente possiede una conoscenza specifica della propria zona, oltre alla conoscenza collettiva |
| Gestione delle anomalie | Algoritmi e applicazioni intelligenti supportano il controllo e l'ottimizzazione | L'agente cerca prima soluzioni nella conoscenza esistente specifica della propria zona e in quella collettiva, e solo laddove necessario genera una nuova soluzione con la propria AI |
| Collaborazione | Coordinamento attraverso componenti, interfacce e politiche di controllo tra i vari livelli della gerarchia | Validazione distribuita delle nuove soluzioni attraverso il voto degli agenti vicini |

## Obiettivi del progetto
Un obiettivo centrale del progetto è dimostrare la capacità di realizzare un ciclo di rilevamento e remediation delle anomalie con tempi di risposta inferiori a 20 millisecondi, attraverso l'esecuzione del ragionamento direttamente all'Edge e il recupero tempestivo di comportamenti già disponibili nella conoscenza federata. La generazione e la validazione collettiva di nuovi comportamenti costituiscono invece un processo di evoluzione e consolidazione della conoscenza che si integra pienamente con le esigenze di tempestività e continuità operativa.


##  Struttura del progetto
Il progetto è organizzato in diverse directory, mantenendo un buon livello di coesione e accoppiamento e garantendo, così, un buon livello di manutenibilità.
Qui è descritta la struttura che caratterizza il progetto al termine dell'intera procedura di installazione

```text
project_FMAR/
│
├── src/                  # Codice sorgente
├── data/                 # Dati di input e output
├── models/               # modelli di intelligenza artificiale
├── llama.cpp/            # Framework per l'esecuzione dei modelli SLM
├── docs/                 # Documentazione tecnica
├── requirements.txt      # Dipendenze 
├── .gitignore            # File esclusi dal versionamento
└── README.md             # Documentazione principale
```

# Installazione
Qui sono descritte le procedure necessarie per installare l'ambiente di sviluppo del progetto FMAR

- Configurazione di Ubuntu attraverso WSL2.
- Installazione degli strumenti di sviluppo.
- Clonazione del repository GitHub.
- Creazione dell'ambiente virtuale Python.
- Installazione delle dipendenze.
- Installazione e compilazione di llama.cpp.
- Download e configurazione dei modelli AI.



## Architettura generale
L'ambiente di lavoro è organizzato secondo questa struttura logica:

```text
Windows
   |
   +-- WSL2     #Ambiente Linux integrato in Windows 
        |
        +-- Ubuntu 24.04        #Sistema operativo Linux 
             |
             +-- Workspace
                  |
                  +-- project_FMAR
                 
```

## 1. Configurazione di Ubuntu attraverso WSL2.
WSL2 consente di utilizzare un ambiente Linux direttamente all'interno di Windows, senza dover installare una macchina virtuale tradizionale.

Aprire PowerShell di Windows ed eseguire:
```powershell
wsl --install Ubuntu-24.04 --name Ubuntu-FMAR
```

Per impostare Ubuntu-FMAR come distribuzione predefinita:
```powershell
wsl --set-default Ubuntu-FMAR
```
Ciò significa che Windows avvierà questa distribuzione, quando esegui semplicemente wsl in powershell,
o ancora più rapidamente, quando apri WSL dal menu Start di Windows.

Se non si vuole impostare Ubuntu-FMAR come distribuzione predefinita, per avviare e accedere a questa distribuzione bisogna eseguire: 
```powershell
wsl -d Ubuntu-FMAR
```


## 2. Installazione degli strumenti di sviluppo.
All'interno del terminale Ubuntu, per aggiornare l'elenco dei pacchetti e installare i pacchetti:
 - python3.12-venv (permette di creare ambienti virtuali Python)

```bash
sudo apt update
sudo apt install -y \
    python3.12-venv \
```

## 3. Clonazione del repositoy GitHub

Per mantenere ordinato l'ambiente di sviluppo, si utilizza una directory principale denominata `workspace`.

Creare la directory:

```bash
cd /
mkdir -p /workspace
```

Accedere alla directory:

```bash
cd /workspace
```

Per scaricare i progetti da GitHub è necessario aver installato Git, in modo da utilizzare git clone.
Il comandore per clonare il repository del progetto FMAR è: 
```bash
git clone https://github.com/grant-ro/project_FMAR.git
```

##  4. Creazione dell'ambiente virtuale Python.

Ogni progetto Python dovrebbe utilizzare un ambiente virtuale indipendente.
Per fare ciò: 

-si accede alla cartella di progetto
```bash
cd /workspace/project_FMAR
```
-si crea l'ambiente virtuale python ".env"
```bash
python3 -m venv .env
```
Il comando crea una directory denominata `.env`, che contiene l'ambiente Python isolato.

-si attiva l'ambiente virtuale python ".env"
```bash
source .env/bin/activate
```
Il terminale mostrerà un prefisso `(.env)`, il che indica che l'ambiente virtuale è attivo.


## 5. Installazione delle dipendenze.

Il file `requirements.txt` contiene l'elenco delle librerie necessarie all'applicazione.
Dopo aver attivato l'ambiente virtuale, esegui il seguentee comando per installare automaticamente tali librerie.

```bash
python3 -m pip install -r requirements.txt
```

## 6. Installazione e compilazione di llama.cpp.

`llama.cpp` è un framework che consente di eseguire localmente modelli linguistici, inclusi quelli distribuiti nel formato GGUF.
Nel progetto viene utilizzato per avviare server AI locali.

È possibile utilizzare il seguente comando, che scarica ed esegue lo script di installazione presente all'URL indicato:
```bash
curl -LsSf https://llama.app/install.sh | sh
```

| Componente | Descrizione |
|---|---|
| `curl` | Scarica contenuti da Internet |
| `-L` | Segue eventuali reindirizzamenti |
| `-s` | Riduce i messaggi mostrati |
| `-S` | Mostra gli errori |
| `-f` | Segnala le risposte HTTP di errore |
| `sh` | Esegue lo script tramite shell |

Assicurarsi che la directory di installazione sia inclusa nella variabile d'ambiente `PATH`:

```bash
export PATH="$HOME/.llama-app:$PATH"
```

Per rendere permanente la modifica:

```bash
echo 'export PATH="$HOME/.llama-app:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verificare che l'installazione sia avvenuta correttamente:

```bash
llama --version
```


## 7. Download e configurazione dei modelli AI.
Il progetto prevede l'utilizzo di diversi modelli AI. Ogni modello presenta caratteristiche differenti in termini di dimensioni, capacità di ragionamento, consumo di memoria e tempi di risposta.

Alcuni di questi sono stati scaricati da piattaforme online e direttamente utilizzati: 
-llama 3.2 1B Instruct, SLM caratterizzato da un'architettura leggera e da 1 miliardo di parametri, adatto all'esecuzione in ambienti con risorse hardware limitate - scaricato da Hugging Face 
-llama 3.1 8B Instruct, SLM caratterizzato da 8 miliardi di parametri. Offre capacità più articolate rispetto al modello precedente, a fronte di un maggiore consumo di memoria e di risorse computazionali.  - scaricato da Hugging Face 
- qwen3.5:4b, SLM da 4 miliardi di parametri, che rappresenta una soluzione intermedia in termini di dimensioni e requisiti computazionali. - scaricato tramite Ollama

Altri sono stati ottenuti mediante addestramento effettuato in locale:
- llama-traffic, SLM ottenuto mediante fine-tuning del modello Llama 3.2 1B Instruct, utilizzando la tecnica LoRA (Low-Rank Adaptation). La personalizzazione mira a migliorare le prestazioni del modello nei compiti specifici legati al dominio del progetto, mantenendo relativamente contenuti i requisiti computazionali e i tempi di risposta.
- agenti DQN, agenti intelligenti addestrati da zero mediante Deep Reinforcement Learning (DRL), utilizzando l'algoritmo Deep Q-Network (DQN).


### Installazione di Hugging Face Hub
Per scaricare la libreria Python huggingface_hub, che permette di scaricare e gestire modelli di intelligenza artificiale ospitati su Hugging Face, bisogna eseguire all'interno dell'ambiente Python:

```bash
pip install -U huggingface_hub
```


### Llama 3.2 1B Instruct
#### Download del modello 
Repository Hugging Face utilizzato:
```text
bartowski/Llama-3.2-1B-Instruct-GGUF
```

Comando utilizzato, da esguire nella cartella project_FMAR, per scaricare il modello nella directory 'models/':
```bash
hf download bartowski/Llama-3.2-1B-Instruct-GGUF \
    --include "*Q4_K_M.gguf" \
    --local-dir models/
```
Il formato Q4_K_M consente di ridurre significativamente le dimensioni del modello mantenendo un compromesso tra consumo di memoria e qualità delle risposte.

#### Avvio del server
Per avviare il modello su un server locale, disponibile sulla porta `11433`.
```bash
llama serve \
    -m models/Llama-3.2-1B-Instruct-Q4_K_M.gguf \
    --host 127.0.0.1 \
    --port 11433 \
    --alias llama-3.2-1b \
    --ctx-size 4096 \
    --parallel 1
```

NOTA: Parametri principali:
| Parametro | Funzione |
|---|---|
| `-m` | Percorso del modello GGUF |
| `--host` | Indirizzo di ascolto |
| `--port` | Porta del server |
| `--alias` | Nome identificativo del modello |
| `--ctx-size` | Dimensione del contesto |
| `--parallel` | Numero di sequenze parallele |



### Llama 3.1 8B Instruct
#### Download del modello 
Repository Hugging Face utilizzato:
```text
bartowski/Meta-Llama-3.1-8B-Instruct-GGUF
```

Comando utilizzato, da esguire nella cartella project_FMAR, per scaricare il modello nella directory 'models/':
```bash
hf download bartowski/Meta-Llama-3.1-8B-Instruct-GGUF \
    --include "*Q4_K_M.gguf" \
    --local-dir models/
```

#### Avvio del server
Per avviare il modello su un server locale, disponibile sulla porta `11435`.
```bash
llama serve \
    -m models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf \
    --host 127.0.0.1 \
    --port 11435 \
    --ctx-size 4096 \
    --parallel 1 \
    --alias llama-3.1-8b
```

### Installazione e configurazione di Ollama
Ollama permette di scaricare, gestire ed eseguire  modelli di intelligenza artificiale ospitati in un catalogo.
Per installarlo bisogna eseguire:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Dopodichè bisogna modificare la configurazione del servizio Ollama gestito da Linux, in modo da personalizzarne il comportamento. 
In particolare vogliamo configurare ollama in modo che usi una directory personalizzata: la nostra cartella 'models/'
Lo si fa mediante systemctl, un programma di Linux che permette di controllare systemd, il sistema di inizializzazione e gestione dei servizi di Linux.
In particolare il seguente comando apre un editor di testo, tramite cui è possibile modificare la configurazione di Ollama.

```bash
sudo systemctl edit ollama
```

Bisogna quindi inserire nell'editor:
```text
[Service]
Environment="OLLAMA_MODELS=/workspace/project_FMAR/models"
```

NOTA: 
| Parametro | Funzione |
|---|---|
| [Service] | Indica che le impostazioni successive riguardano il servizio. |
|Environment | Permette di definire una variabile d'ambiente che sarà disponibile al processo Ollama. |
| OLLAMA_MODELS | È una variabile d'ambiente riconosciuta da Ollama, che indica dove conservare i modelli AI scaricati. |
| '/workspace/project/models` | È il percorso della cartella in cui vogliamo conservare i modelli. |

Salvare il file e uscire dall'editor:
1.	Premi CTRL + X per uscire.
2.	Premi Y per confermare di voler salvare
3.	Premi INVIO.

Applicare le modifiche:
-fa rileggere a systemd le modifiche appena salvate.
-riavvia Ollama e applica la nuova variabile OLLAMA_MODELS al servizio.

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Ollama è ora attivo. D'ora in poi puoi:
- Fermarlo quando hai finito:
```bash
sudo systemctl stop ollama
```

- Avviarlo nuovamente quando ti serve:
```bash
sudo systemctl start ollama
```

### Qwen3.5:4b
#### Download e configurazione del modello
Per scaricare il modello dal catalogo Ollama, eseguire: 
```bash
ollama pull qwen3.5:4b
```

Creare un file denominato `Modelfile` che contiene le informazioni di configurazione del modello:
```bash
cat > ~/Modelfile <<'EOF'
FROM qwen3.5:4b
PARAMETER num_ctx 8192
PARAMETER temperature 0.2
PARAMETER top_p 0.9
EOF
```

NOTA:
| Parametro | Descrizione |
|---|---|
| `FROM` | Modello di partenza |
| `num_ctx` | Dimensione del contesto |
| `temperature` | Livello di variabilità delle risposte |
| `top_p` | Parametro di campionamento |

Creare il modello personalizzato:
```bash
ollama create qwen-rete -f ~/Modelfile
```

#### Avviare il server
Per avviare il modello su un server locale, disponibile in modo predefinito sulla porta `11434`.
```bash
ollama run qwen-rete
```


### llama-traffic 
#### Download del modello
Il modello llama-traffic non è disponibile online o mediante cloning del repository:
viene distribuito esclusivamente tramite una chiavetta USB,  che contiene un archivio .tar, agli utenti autorizzati del progetto.
è tuttavia possibile per l'utente produrre localmente il modello mediante training.

#### Avvio del server
Per prima cosa, posizionarsi nella cartella principale del progetto ed eseguire:

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```

Il comando scarica il repository ufficiale di `llama.cpp`, creando una cartella omonima all'interno del progetto.
Se la cartella `llama.cpp` è già presente, non è necessario eseguire nuovamente il comando.

Entrare nella cartella appena scaricata:
```bash
cd llama.cpp
```

Installare le dipendenze Python:
```bash
pip install -r requirements.txt
```

Successivamente, tornare nella cartella principale del progetto e compilare `llama.cpp`:
```bash
cmake -B llama.cpp/build llama.cpp
cmake --build llama.cpp/build --config Release -j
```
Al termine della compilazione saranno disponibili gli eseguibili necessari per utilizzare il modello.

Avendo già copiato il modello nella cartella 'models/' del progetto è sufficiente avviarlo e renderlo disponibile sulla porta `11432`. Dalla directory principale del progetto llama.cpp, eseguire:

```bash
./llama.cpp/build/bin/llama-server \
    -m models/llama-traffic.gguf \
    --host 127.0.0.1 \
    --port 11432 \
    --alias llama-traffic \
    --ctx-size 4096 \
    --parallel 1
```

### DQN models 
#### Download del modello
I modelli DQN non sono disponibile online o mediante cloning del repository:
vengono distribuiti esclusivamente tramite una chiavetta USB,  che contiene un archivio .tar, agli utenti autorizzati del progetto.
Tuttavia, è possibile per l'utente addestrare localmente i modelli. Per ulteriori informazioni vedere il progetto project_DQN 

#### Avvio del server
Una volta copiato i modelli nella cartella 'models/' del progetto, non è necessario avviarli manualmente.

# Utilizzo
Per avviare il programma principale è sufficiente entrare nella cartella src ed eseguire il comando
```bash
python app.py
```

Una volta avviato il programma, l'applicazione sarà accessibile tramite browser web, collegandosi al seguente indirizzo:

http://localhost:5000

L'interfaccia dell'applicazione verrà quindi visualizzata direttamente nel browser.

Per ulteriori informazioni relative all'utilizzo del programma principale, consultare il seguente [README](src/README.md)

# Note
Per ulteriori informazioni relative alla gestione e formato dei dati in input e output prodotti dal progetto, consultare il seguente [README](data/README.md):
Per ulteriori informazioni relative alle utilities che affiancano il programma principale, consultare il seguente [README](src/utils/README.md)

# Autori
Granturco Roberta

