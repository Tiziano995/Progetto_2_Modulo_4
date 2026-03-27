Progetto 2 - Generazione Testo con LSTM sulla Divina Commedia
Questo progetto e' stato sviluppato per il Progetto 2 del Modulo 4 del corso Epicode. L'obiettivo principale e' addestrare una rete neurale ricorrente (LSTM) a livello di carattere per generare testo in stile dantesco a partire da un prompt iniziale.

==================================================================================================================================
Scenario del progetto
==================================================================================================================================
Il notebook sostituisce il classico dataset di Shakespeare con la Divina Commedia, scaricata da URL, e costruisce una pipeline completa di:
- preprocessing carattere -> indice
- training LSTM con checkpoint dei pesi
- inferenza testuale con controllo della temperatura

L'esperimento finale confronta tre livelli di temperatura (0.2, 1.0, 2.0) per valutare l'equilibrio tra coerenza e creativita' del testo generato.

==================================================================================================================================
Struttura del progetto
==================================================================================================================================
Progetto_2_Modulo_4
    ├── Progetto_2_Modulo_4.ipynb     # Notebook principale del progetto
    ├── training_checkpoints_dante/    # Checkpoint pesi salvati durante il training
    └── README.md                      # Documentazione del progetto

==================================================================================================================================
Descrizione dettagliata delle sezioni
==================================================================================================================================

==================================================================================================================================
## Sezione 1: Importazioni e Setup
Obiettivo: preparare ambiente e librerie necessarie.
==================================================================================================================================

Librerie principali utilizzate:
- TensorFlow / Keras
- NumPy
- Requests
- OS / Time

Risultato: ambiente pronto per caricamento dati, training e inferenza.

==================================================================================================================================
## Sezione 2: Download del Dataset (Divina Commedia)
Obiettivo: scaricare il corpus testuale in italiano con gestione robusta degli errori.
==================================================================================================================================

Passaggi eseguiti:
- Download da URL principale
- Disattivazione warning SSL in ambiente notebook
- Gestione eccezioni HTTP
- Fallback su URL di backup GitHub
- Forzatura encoding UTF-8

Risultato: testo caricato correttamente e pronto per il preprocessing.

==================================================================================================================================
## Sezione 3: Preprocessing e Vocabolario
Obiettivo: convertire il testo in rappresentazione numerica.
==================================================================================================================================

Passaggi eseguiti:
- Estrazione vocabolario univoco di caratteri
- Costruzione mapping char2idx e idx2char
- Vettorizzazione completa del corpus in interi

Dato rilevato nel notebook:
- Caratteri unici nel corpus: 69

Risultato: dataset numerico pronto per la creazione delle sequenze.

==================================================================================================================================
## Sezione 4: Costruzione dataset TensorFlow
Obiettivo: preparare finestre sequenziali input/target per il training autoregressivo.
==================================================================================================================================

Configurazione usata:
- seq_length = 80
- BATCH_SIZE = 64
- BUFFER_SIZE = 10000

Passaggi eseguiti:
- Creazione dataset da tensor slices
- Batch in chunk da seq_length + 1
- Split input/target shiftato di un carattere
- Shuffle e batching finale

Risultato: pipeline tf.data ottimizzata per training LSTM.

==================================================================================================================================
## Sezione 5: Architettura del Modello LSTM
Obiettivo: definire e validare la rete neurale.
==================================================================================================================================

Architettura:
- Embedding(vocab_size, 256)
- LSTM(1024, stateful=True, return_sequences=True)
- Dense(vocab_size)

Risultato: modello costruito e verificato sulla shape dell'output.

==================================================================================================================================
## Sezione 6: Addestramento e checkpoint
Obiettivo: addestrare il modello e salvare i pesi a ogni epoca.
==================================================================================================================================

Scelte principali:
- Loss: sparse categorical crossentropy (from_logits=True)
- Optimizer: Adam
- Epochs: 10
- Checkpoint path: training_checkpoints_dante/ckpt_{epoch}.weights.h5

Risultato: modello addestrato con salvataggi progressivi per riuso in inferenza.

==================================================================================================================================
## Sezione 7: Generazione del Testo
Obiettivo: ricostruire il modello in batch size 1 e generare testo da prompt.
==================================================================================================================================

Passaggi eseguiti:
- Ricostruzione modello di inferenza
- Caricamento ultimo checkpoint disponibile
- Definizione funzione genera_testo()
- Sampling probabilistico con temperatura

Risultato: pipeline di text generation pronta per esperimenti.

==================================================================================================================================
## Sezione 8: Tuning della Temperatura
Obiettivo: confrontare qualita' del testo al variare della temperatura.
==================================================================================================================================

Esperimenti eseguiti con prompt iniziale "Nel mezzo ":
- Temperatura 0.2: testo piu' conservativo e ripetitivo
- Temperatura 1.0: compromesso tra coerenza e varieta'
- Temperatura 2.0: testo piu' creativo ma piu' rumoroso

Conclusione operativa del notebook:
- Temperatura 1.0 e' in genere la piu' bilanciata per leggibilita' e creativita'.

==================================================================================================================================
Guida all'Esecuzione
==================================================================================================================================
1. Requisiti di sistema
- Python 3.10+
- Jupyter Notebook o VS Code con estensione Jupyter

2. Installazione dipendenze
Eseguire nel virtual environment:
pip install tensorflow numpy requests urllib3 jupyter

3. Avvio notebook
jupyter notebook

Aprire:
Progetto_2_Modulo_4.ipynb

Eseguire le celle in ordine sequenziale dall'alto verso il basso.

==================================================================================================================================
Risultati ottenuti
==================================================================================================================================
| Sezione                                | Output                                               | Dettaglio                                                  |
|----------------------------------------|------------------------------------------------------|------------------------------------------------------------|
| 1                                      | Setup ambiente                                       | Import librerie e verifica TensorFlow                      |
| 2                                      | Download corpus                                      | Divina Commedia scaricata con fallback                     |
| 3                                      | Preprocessing caratteri                              | Vocabolario e mapping char2idx/idx2char                   |
| 4                                      | Dataset training                                     | Sequenze input/target con tf.data                          |
| 5                                      | Modello LSTM                                         | Embedding + LSTM stateful + Dense                          |
| 6                                      | Addestramento                                        | 10 epoche con salvataggio checkpoint                       |
| 7                                      | Inferenza testuale                                   | Generazione autoregressiva da prompt                       |
| 8                                      | Analisi temperature                                  | Confronto 0.2 vs 1.0 vs 2.0                                |

==================================================================================================================================
Note tecniche
- L'approccio character-level e' robusto su testi con vocabolari ridotti, ma puo' richiedere molte epoche per produrre testo piu' coerente.
- LSTM stateful mantiene lo stato tra batch, ma richiede attenzione alla dimensione batch in training/inferenza.
- La temperatura modifica la distribuzione di campionamento: valori bassi rendono output deterministico, valori alti aumentano casualita'.
- Se il prompt contiene caratteri non presenti nel vocabolario, e' necessario un prompt alternativo compatibile.

Tecnologie utilizzate
| Tecnologia               | Utilizzo                                               |
|--------------------------|--------------------------------------------------------|
| TensorFlow / Keras       | Costruzione modello, training, checkpoint, inferenza   |
| NumPy                    | Mapping e gestione array numerici                      |
| Requests                 | Download corpus testuale da URL                        |
| Urllib3                  | Gestione warning SSL in ambiente notebook              |
| Jupyter Notebook         | Sviluppo, esperimenti e presentazione del progetto     |

==================================================================================================================================

Progetto svolto da: Tiziano Russo
Corso: Master in Python, AI & Machine Learning