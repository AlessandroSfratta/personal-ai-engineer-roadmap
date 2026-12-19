# Laboratori e progetti di AI Engineering

Queste schede descrivono attività **pianificate**. Per ciascuna indicano cosa costruire, quale confronto fare e quale risultato conservare. La roadmap distingue i progetti già consultabili e collega gli step alle 13 aree. Per riprendere una lezione o il materiale di un laboratorio si può usare l’indice delle risorse. [Roadmap](./ai-engineer-roadmap.md) · [Risorse](./RISORSE.md)

## Cinque progetti da portfolio

| Progetto | Scelta tecnica da motivare | Risultato previsto |
| --- | --- | --- |
| **Local SLM App (Ollama)** | Confrontare tre piccoli modelli locali sullo stesso hardware e sullo stesso insieme di richieste. | Demo offline e tabella con qualità, memoria, latenza e condizioni di licenza. [Step 15](./ai-engineer-roadmap.md#step-15) |
| **Fine-Tuning LoRA & DPO** | Partire da una baseline per estrazione JSON o chiamata a strumenti. Confrontare prompting e adattamento supervisionato con LoRA o QLoRA. Aggiungere DPO quando sono disponibili coppie di preferenza. | Notebook riproducibile, configurazione dell’adapter e confronto prima/dopo su esempi esclusi dal training. [Step 15.5](./ai-engineer-roadmap.md#step-15-5) |
| **Production RAG «Ask My Docs»** | Decidere se la ricerca vettoriale migliora BM25, poi misurare cosa aggiungono ricerca ibrida e riordinamento dei risultati. | Assistente documentale con citazioni verificabili, criteri di astensione e test di regressione in CI. [Step 19](./ai-engineer-roadmap.md#step-19) · [Step 20](./ai-engineer-roadmap.md#step-20) |
| **Real-Time Multimodal App** | Suddividere il tempo di risposta tra acquisizione, modello, strumenti e restituzione in streaming. Scegliere come proseguire se una modalità o uno strumento diventa indisponibile. | Demo con budget di latenza, prove di interruzione e ripresa, casi di errore e comportamento degradato. [Step 21](./ai-engineer-roadmap.md#step-21) |
| **Monitoring & Observability** | Risalire da una risposta lenta, costosa o errata alla fase del servizio che l’ha prodotta. | Cruscotto di qualità, costo e latenza p50/p95, tracce per richiesta, soglie di regressione e procedura di ripristino. [Step 22](./ai-engineer-roadmap.md#step-22) |

### Tappe intermedie del portfolio

I numeri del portfolio identificano le tappe di consegna. Alcune alimentano più di uno dei cinque progetti.

| Tappa | Cosa si conserva |
| --- | --- |
| **#1 · Language Identification** | Classificatore di testi con baseline, risultati per lingua ed esempi di lingue confuse tra loro. [Step 8](./ai-engineer-roadmap.md#step-8) |
| **#2 · API ML in Docker** | Servizio di previsione testato, immagine del container e procedura per avviarlo o ripristinarlo. [Step 9](./ai-engineer-roadmap.md#step-9) · [Step 10](./ai-engineer-roadmap.md#step-10) |
| **#3 · Ask My Docs** | Prima il componente **Hybrid Retrieval (BM25 + vector)**, poi la generazione delle risposte con citazioni e la valutazione dell’intero sistema. [Area 7](./ai-engineer-roadmap.md#area-07) |
| **#4 · Agente e applicazione multimodale** | Agente con almeno due strumenti, memoria e controlli sulle azioni. La demo multimodale aggiunge la prova in tempo reale. [Area 8](./ai-engineer-roadmap.md#area-08) |
| **#5 · Kit di preparazione alla produzione** | Piano di valutazione, cruscotto, controlli di accesso e manuale operativo per i progetti precedenti. [Area 9](./ai-engineer-roadmap.md#area-09) |
| **#6 · Interfaccia web facoltativa** | Una pagina accessibile per provare le demo, raggiungere il codice e leggere risultati e limiti. [Step 24](./ai-engineer-roadmap.md#step-24) |

## Dallo sviluppo software al primo modello

| Schede | Attività e prova da conservare |
| --- | --- |
| [1 · Ambiente](./ai-engineer-roadmap.md#step-1) · [2 · Python](./ai-engineer-roadmap.md#step-2) | Ricreare un ambiente da shell con Git e dipendenze dichiarate. Confrontare la precisione di float16, bfloat16 e float32. Scrivere una CLI che gestisca input, file ed eccezioni e motivare il costo delle operazioni sulle strutture dati. |
| [3 · Moduli e tipi](./ai-engineer-roadmap.md#step-3) · [4 · Test](./ai-engineer-roadmap.md#step-4) | Convertire la CLI in un pacchetto installabile con classi, dataclass e interfacce tipizzate. Usare fixture e casi limite per verificare parsing, contratti ed errori. Eseguire i test in CI e controllare che il comportamento sopravviva a un refactoring. |
| [5 · Affidabilità](./ai-engineer-roadmap.md#step-5) | Distinguere gli errori transitori da quelli permanenti, impostare timeout e tentativi limitati con attese crescenti. Usare log strutturati per ricostruire un guasto. Verificare avvio, arresto e riavvio del servizio in un container. |
| [6 · Baseline ML](./ai-engineer-roadmap.md#step-6) · [7 · Valutazione](./ai-engineer-roadmap.md#step-7) | Collegare probabilità, algebra lineare e gradienti a un esempio di apprendimento. Fissare seed e split, addestrare la baseline, ripetere il preprocessing dentro ciascun fold e confrontare modelli con validazione incrociata. Conservare errori, variabilità e scelte di iperparametri. |
| [7.5 · Qualità dei dati](./ai-engineer-roadmap.md#step-7-5) · [8 · Language Identification](./ai-engineer-roadmap.md#step-8) | Preparare un manifest con origine, licenza, schema, regole di annotazione e suddivisioni. Separare i duplicati prima del test. Applicare la pipeline al classificatore di lingua e documentare metriche per classe e casi ambigui. |
| [9 · REST](./ai-engineer-roadmap.md#step-9) · [10 · Distribuzione](./ai-engineer-roadmap.md#step-10) | Versionare lo schema di previsione, verificare gli endpoint di previsione e salute e confrontare l’output del servizio con il notebook. Incapsulare la stessa pipeline in Docker con log, metriche, test di avvio e istruzioni di ripristino. |
| [10.5 · Infrastruttura](./ai-engineer-roadmap.md#step-10-5) | Disegnare il percorso di un carico di inferenza attraverso CPU, GPU, memoria, rete e storage. Misurare utilizzo e latenza sul carico dichiarato. Annotare i vincoli di alimentazione e raffreddamento quando si dimensiona un ambiente GPU. |
| [11 · SQL](./ai-engineer-roadmap.md#step-11) · [12 · Analisi vendite](./ai-engineer-roadmap.md#step-12) · [13 · NoSQL](./ai-engineer-roadmap.md#step-13) | Verificare granularità, join, aggregazioni e funzioni finestra su dati dimostrativi. Leggere il piano di esecuzione e documentare i denominatori dei KPI. Ripetere i controlli su documenti semi-strutturati con una pipeline ETL che gestisca valori mancanti, schema e duplicati. |

### Prove sui dati e sul classificatore di lingua

| Scheda | Prova da riprodurre |
| --- | --- |
| [7.5 · Test sui dati](MATERIALI.md#ml-dati) | Partire da un campione valido, poi introdurre un difetto alla volta. Conservare per ogni caso il controllo fallito e il messaggio che identifica il problema. |
| [7.5 · Previsione temporale](MATERIALI.md#ml-serie-temporali) | Disegnare le finestre temporali e addestrare ogni modello solo sul passato. Confrontare gli errori a parità di orizzonte e descrivere un caso in cui la previsione stagionale è competitiva o fallisce. |
| [8 · Valutazione di Language ID](MATERIALI.md#ml-lingua) | Riportare la numerosità dei gruppi e gli errori prima e dopo una modifica. Fissare prima del test quale regressione impedirebbe il rilascio. |
| [10 · Monitoraggio del servizio](MATERIALI.md#ml-rilascio) | Conservare gli identificativi della versione servita e documentare nel manuale operativo come indagare una variazione dei dati e quando ripristinare il modello precedente. |

### Laboratori tabellari e di visione

Si sceglie una variante in funzione del compito che si vuole approfondire. I laboratori su temi sanitari usano dati pubblici o sintetici per esercitazioni di ricerca. Le metriche descrivono il campione studiato.

| Laboratorio pianificato | Confronto e risultato |
| --- | --- |
| **LAB-HEART · Heart Disease** | Dichiarare la coorte del dataset UCI e la definizione del target. Confrontare regressione logistica e modelli ad alberi sullo stesso split, scegliendo la soglia sulla validazione. Riportare calibrazione ed errori. [Step 6](./ai-engineer-roadmap.md#step-6) |
| **LAB-DIABETES · Classificazione tabellare** | Variante di LAB-HEART. Controllare popolazione, significato degli zeri e missing prima del confronto. Verificare la parità tra notebook, API e, se realizzata, form dimostrativa Streamlit. [Step 7](./ai-engineer-roadmap.md#step-7) · [Step 10](./ai-engineer-roadmap.md#step-10) |
| **LAB-ASL · Sign Language MNIST** | Confrontare un classificatore semplice con una piccola CNN su immagini di segni. Riportare macro-F1, matrice di confusione e limiti del passaggio a immagini reali. [Step 7](./ai-engineer-roadmap.md#step-7) |
| **LAB-PNEUMONIA · Classificazione di radiografie** | Verificare origine delle etichette e separazione per paziente. Confrontare un estrattore congelato con il fine-tuning e analizzare falsi positivi e negativi. [Step 15.5](./ai-engineer-roadmap.md#step-15-5) |
| **LAB-SKIN · Classificazione di lesioni** | Esplicitare le classi e dividere i campioni per lesione o paziente. Valutare come cambiano gli errori per classe con il transfer learning. [Step 15.5](./ai-engineer-roadmap.md#step-15-5) |
| **LAB-DEEPFAKE · Analisi video** | Estensione di visione. Separare identità, originali e derivati tra gli split. Aggregare le previsioni dei frame a livello video e confrontare ROC-AUC e log-loss anche su sorgenti o manipolazioni nuove. [Step 15.5](./ai-engineer-roadmap.md#step-15-5) |
| **LAB-LGG · Segmentazione MRI** | Estensione con U-Net. Verificare gli abbinamenti immagine–maschera, trattare le maschere vuote e calcolare Dice e IoU per paziente. Confrontare visivamente errori e annotazioni. [Step 15.5](./ai-engineer-roadmap.md#step-15-5) |

## Modelli linguistici, applicazioni e agenti

| Schede | Attività e prova da conservare |
| --- | --- |
| [15 · Scelta del modello](./ai-engineer-roadmap.md#step-15) | Collegare tokenizzazione, attenzione, KV cache e dimensione del modello al costo d’inferenza. Motivare la scelta tra servizio remoto e modello locale sulla base di qualità, licenza, privacy, memoria e tempi misurati. Aggiungere alla guida [uno schema dei pesi condivisi](MATERIALI.md#looped-transformers) e un confronto con blocchi distinti. |
| [15.5 · Adattamento](./ai-engineer-roadmap.md#step-15-5) | Costruire con Hugging Face il ciclo di tokenizzazione, training, checkpoint e valutazione. Studiare PEFT, LoRA/QLoRA e dati di preferenza per DPO. Come estensione, confrontare distillazione, fusione di modelli o addestramento su più compiti mantenendo fisso il test. |
| [15.6 · Strategia](./ai-engineer-roadmap.md#step-15-6) · [18.5 · Adozione](./ai-engineer-roadmap.md#step-18-5) | Definire un problema, una soluzione di base e un costo totale. Confrontare sviluppo interno, acquisto o collaborazione. Per il pilota Q&A specificare responsabili, criterio di successo, formazione degli utenti e condizioni per interrompere o ampliare il servizio. |
| [16 · API per LLM](./ai-engineer-roadmap.md#step-16) · [17 · Prompt](./ai-engineer-roadmap.md#step-17) | Provare richieste a un’API conversazionale con limiti di token, cache, idempotenza e costo per richiesta. Confrontare prompt zero-shot e few-shot sullo stesso insieme di casi. Se la qualità ristagna, risalire a dati, contesto, scelta del modello e validazione del risultato. |
| [14 · Estrazione e privacy](./ai-engineer-roadmap.md#step-14) · [18 · Q&A](./ai-engineer-roadmap.md#step-18) | Estrarre campi da un corpus sintetico, oscurare gli identificatori di prova e controllare fedeltà e schema. Nella demo Q&A riprodurre sia una risposta supportata sia un caso in cui mancano informazioni. |
| [19 · Ricerca](./ai-engineer-roadmap.md#step-19) · [20 · RAG](./ai-engineer-roadmap.md#step-20) | Annotare i documenti pertinenti per domanda e misurare Recall@k e MRR per BM25, vettori e ricerca ibrida. Variare dimensione dei passaggi, espansione della domanda e reranking. Controllare che la citazione giustifichi la risposta e che il sistema si astenga quando manca la fonte. |
| [21 · Agenti e multimodalità](./ai-engineer-roadmap.md#step-21) | Confrontare una sequenza fissa con un grafo LangGraph a rami condizionali. Verificare memoria, scelta dello strumento, checkpoint, cicli limitati e intervento umano. Misurare completamento del compito e latenza anche quando uno strumento fallisce. |

| Laboratorio pianificato | Estensione e verifica |
| --- | --- |
| [20 · Ripresa dell’indicizzazione](MATERIALI.md#rag-ripresa) | In Ask My Docs simulare un’interruzione, ripartire e accorciare un documento. Verificare che gli identificativi e i contenuti coincidano con quelli di un indice ricostruito da zero. Contare duplicati, frammenti obsoleti e ricalcoli separatamente. |
| [21 · Calibrazione del router](MATERIALI.md#agenti-soglia) | Confrontare l’instradamento sempre automatico con la soglia fissata sui dati di calibrazione. Sul test finale riportare errore di calibrazione, copertura, accuratezza dei casi automatici e invii a una persona. Documentare anche l’eventuale assenza di una soglia adeguata. |
| **LAB-NOTES · Riassunto di note sintetiche** | Preparare riferimenti alle frasi sorgente, confrontare un riassunto estrattivo e uno generato. Annotare omissioni, aggiunte, cifre e negazioni alterate. Conservare gli errori come casi di regressione. [Step 14](./ai-engineer-roadmap.md#step-14) · [Step 17](./ai-engineer-roadmap.md#step-17) |
| **LAB-MEDGEMMA · Local MedGemma Assistant** | Estendere la Local SLM App con MedGemma, Ollama e Open WebUI. Confrontare i risultati testuali con due modelli generalisti sul corpus sintetico, verificare il caricamento di un’immagine didattica e misurare memoria e latenza offline. [Step 15](./ai-engineer-roadmap.md#step-15) |
| **LAB-GUARDRAILS · Enterprise RAG Guardrails** | Estendere Ask My Docs con permessi verificati lato server prima del recupero dei documenti. Su ruoli e documenti fittizi controllare il contesto ammesso, le citazioni, l’oscuramento degli identificatori e la risposta di ripiego. Misurare errori dei filtri e latenza aggiunta. [Step 22](./ai-engineer-roadmap.md#step-22) |

## Cinque componenti dello Step 22

Le cinque prove si eseguono sullo stesso servizio. Il materiale che producono confluisce nel kit di preparazione alla produzione. [Step 22 · LLMOps](./ai-engineer-roadmap.md#step-22)

| Componente | Attività | Evidenza attesa |
| --- | --- | --- |
| **22.A · Application Architecture** | Definire costruzione del contesto, chiamate a strumenti, code asincrone, routing dei modelli, fallback e invalidazione della cache. | Diagramma della richiesta e una prova riproducibile del percorso alternativo quando un componente fallisce. |
| **22.B · Inference Optimization** | Separare limiti di calcolo e memoria. Confrontare batching, quantizzazione, KV cache e cache dei prefissi. Provare lo stesso adapter nel runtime di serving. | Benchmark di tempo al primo token, tempo per token successivo, throughput, costo e latenza p50/p95, a parità di qualità richiesta. |
| **22.C · Evaluation & Testing** | Seguire [AI Evals Full Course](./MATERIALI.md#ai-evals-marina-wyss) dopo RAG e agenti. Costruire una suite di regressione, confrontare metriche automatiche e valutazione umana e analizzare gli errori tramite tracce. Misurare risposte senza supporto, bias e correttezza funzionale sui casi pertinenti. | Casi di test versionati, rubrica, confronto judge/annotazioni umane, soglia per accettare il rilascio ed evidenza degli errori che la soglia intercetta; distinguere tracce predisposte ed esecuzioni proprie. |
| **22.D · Security, Privacy & Ethics** | Verificare permessi minimi, isolamento degli strumenti, gestione di identificatori sintetici e resistenza a istruzioni indesiderate. Documentare impatti, limiti e responsabilità. | Matrice degli accessi e verifiche su input, documenti recuperati e risposte usando LAB-GUARDRAILS. |
| **22.E · User Feedback Integration** | Distinguere giudizi espliciti dai segnali d’uso. Selezionare un errore, farlo riesaminare e trasformarlo in un test. Confrontare le versioni dopo la correzione. | Registro della revisione, nuova prova di regressione e aggiornamento della procedura operativa. |

## Dalla validazione al rilascio

| Schede | Attività e prova da conservare |
| --- | --- |
| [22.5 · Laboratorio NVIDIA](./ai-engineer-roadmap.md#step-22-5) | Distribuire un modello o un agente già valutato sul runtime prescelto. Collegare configurazione, dimensionamento e feedback alle misure di memoria, qualità e tempo di risposta. |
| [25 · Agenti nello sviluppo](./ai-engineer-roadmap.md#step-25) · [26 · MCP](./ai-engineer-roadmap.md#step-26) | Tradurre un compito in un piano verificabile e limitare gli strumenti alla risorsa necessaria. Verificare nel workflow GitHub quali operazioni richiedono approvazione, dove sono registrate e come ripristinare lo stato precedente. |
| [27 · Memoria e valutazione](./ai-engineer-roadmap.md#step-27) · [28 · Più agenti](./ai-engineer-roadmap.md#step-28) | Scegliere durata e ambito della memoria. Verificare la ripresa da uno stato persistente in presenza di contesto obsoleto. Nelle elaborazioni parallele risolvere i conflitti, fermare un agente e ricostruire la sequenza di decisioni. |
| [23 · Comunicazione tecnica](./ai-engineer-roadmap.md#step-23) · [24 · Demo web](./ai-engineer-roadmap.md#step-24) | Spiegare una scelta di progettazione usando benchmark e limiti osservati. Per una demo facoltativa collegare React a un’API, verificare la navigazione responsive e mantenere dati dimostrativi e istruzioni di avvio riproducibili. |
| [29 · Governance](./ai-engineer-roadmap.md#step-29) | Descrivere lungo il ciclo di vita proprietario del sistema, fornitori, impatti, controlli e modalità di riesame. Raccogliere in un dossier le prove per rilascio, monitoraggio e dismissione. |
| [30 · Cloud](./ai-engineer-roadmap.md#step-30) | Scegliere una variante tra AWS, Azure, Google Cloud e Databricks. Collegare identità, pipeline dati, rilascio, metriche e costi a un solo progetto e documentarne il ripristino. |
| [31 · Cluster GPU](./ai-engineer-roadmap.md#step-31) · [32 · Operations](./ai-engineer-roadmap.md#step-32) | Validare hardware, driver, partizionamento GPU, rete e storage prima dei benchmark. Leggere le code di Slurm o Kubernetes, identificare un collo di bottiglia e documentare il recupero del servizio. |
| [33 · Training distribuito](./ai-engineer-roadmap.md#step-33) · [36 · Agenti distribuiti](./ai-engineer-roadmap.md#step-36) | Per il training confrontare parallelismo, memoria e costo con una sola GPU e verificare la ripresa dal checkpoint. Nella variante agentica misurare il servizio sotto carico e il recupero dopo il guasto di un componente. |
| [34 · Edge](./ai-engineer-roadmap.md#step-34) · [35 · Simulazione](./ai-engineer-roadmap.md#step-35) | Convertire o quantizzare un modello per il dispositivo scelto e misurare qualità, memoria, energia e latenza. In Isaac Sim e Isaac Lab ripetere uno scenario, registrare successi e fallimenti e documentare i limiti del trasferimento su hardware. Per scene e asset, approfondire OpenUSD. |
