# Roadmap AI Engineer

Progettare applicazioni che usano modelli di machine learning e modelli linguistici, misurarne la qualità e mantenerle in esercizio. Il percorso parte da Python e arriva a ricerca documentale, agenti, governance e infrastruttura. Per orientarsi tra corsi, documentazioni ed esami, sono disponibili i [materiali per area](MATERIALI.md), l’[indice delle risorse](RISORSE.md) e il [catalogo delle certificazioni](CERTIFICAZIONI.md).

## Come orientarsi

Gli argomenti e le prove dei singoli progetti sono raccolti nei [laboratori](LABORATORI.md).

Le **13 aree** indicano l’ordine didattico. I numeri delle **42 schede** rimangono riferimenti stabili. Per questo alcune schede compaiono dove servono i loro prerequisiti: l’estrazione da testo è nell’area delle applicazioni e i sistemi agentici distribuiti sono nell’area cloud. Gli esercizi nelle tabelle descrivono risultati attesi. I progetti già consultabili sono indicati con un collegamento al codice.

1. [Python e ingegneria del software](#area-01)
2. [Matematica, machine learning e dataset](#area-02)
3. [API, container e messa in produzione ML](#area-03)
4. [SQL, NoSQL e data engineering](#area-04)
5. [Deep learning, transformer, LLM e fine-tuning](#area-05)
6. [Applicazioni AI, prompting, strategia e adozione](#area-06)
7. [Embeddings, ricerca e RAG](#area-07)
8. [Agenti, workflow e multimodalità](#area-08)
9. [Produzione, LLMOps e sviluppo agentico su GitHub](#area-09)
10. [Portfolio, frontend e preparazione ai colloqui](#area-10)
11. [Governance e gestione del ciclo di vita AI](#area-11)
12. [Cloud, GPU e training distribuito](#area-12)
13. [Edge AI, robotica e simulazione](#area-13)

## Progetto consultabile

**Ricerca semantica su testi.** Il prototipo Python usa BGE-M3 per rappresentare frasi e domande come vettori, ordina le frasi per similarità coseno e visualizza le relazioni con t-SNE. Il codice mostra la fase di recupero delle informazioni. La generazione di risposte con citazioni è l’obiettivo della scheda 20. [Repository e codice](https://github.com/AlessandroSfratta/simple-rag-system-python)

<a id="area-01"></a>

## 1. Python e ingegneria del software

Costruire componenti Python verificabili e gestire gli errori prima di collegare un modello. Il lavoro corrente si concentra su test, affidabilità e container. [Materiali e prima esercitazione](MATERIALI.md#area-01) · [Tutte le risorse dell’area](RISORSE.md#fonti-01)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-1"></a>**1 · Ambiente di sviluppo** | Rendere un ambiente Python riproducibile con Git, dipendenze dichiarate e istruzioni di avvio. |
| <a id="step-2"></a>**2 · Python e algoritmi** | Usare funzioni e strutture dati in una piccola applicazione a riga di comando, motivando la complessità delle operazioni. |
| <a id="step-3"></a>**3 · Moduli, tipi e interfacce** | Trasformare gli script in un pacchetto installabile con tipi, interfacce e gestione degli input. |
| <a id="step-4"></a>**4 · Test e manutenibilità** | Automatizzare test unitari e di integrazione con pytest e GitHub Actions. Verificare anche il comportamento del codice generato con assistenza AI. |
| <a id="step-5"></a>**5 · Affidabilità e container** | Isolare i guasti con log, timeout e tentativi limitati. Eseguire il servizio in un container e verificarne l’intero ciclo di vita. |

<a id="area-02"></a>

## 2. Matematica, machine learning e dataset

Partire da una soluzione di riferimento e verificare su dati separati se il modello migliora davvero. Statistica, algebra lineare e calcolo servono a spiegare gli esperimenti. [Materiali e prima esercitazione](MATERIALI.md#area-02) · [Tutte le risorse dell’area](RISORSE.md#fonti-02)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-6"></a>**6 · Modello di riferimento** | Addestrare una baseline riproducibile per classificazione o regressione e scegliere metriche coerenti con il problema. Distinguere capacità specifiche, AGI e superintelligenza, separando risultati osservati e ipotesi. |
| <a id="step-7"></a>**7 · Valutazione dei modelli** | Confrontare i risultati con validazione incrociata e analisi degli errori. Riconoscere sbilanciamento e contaminazione tra train e test. |
| <a id="step-7-5"></a>**7.5 · Qualità del dataset** | Controllare provenienza, etichette, duplicati e suddivisioni dei dati. Produrre un rapporto di qualità. Applicare i [test sui dati](MATERIALI.md#ml-dati) e confrontare tre metodi di [previsione temporale](MATERIALI.md#ml-serie-temporali). |
| <a id="step-8"></a>**8 · Identificazione della lingua** | Costruire un classificatore di testi e riportare errori e metriche per lingua. [Misurare la qualità per lunghezza del testo e verificare il comportamento del modello](MATERIALI.md#ml-lingua). |

<a id="area-03"></a>

## 3. API, container e messa in produzione ML

Rendere utilizzabile una previsione da un’altra applicazione e documentare cosa serve per eseguire il servizio. [Materiali e prima esercitazione](MATERIALI.md#area-03) · [Tutte le risorse dell’area](RISORSE.md#fonti-03)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-9"></a>**9 · API REST per modelli** | Definire input e output di un servizio FastAPI. Testare la previsione, gli input errati e il controllo di salute. |
| <a id="step-10"></a>**10 · Distribuzione del servizio** | Creare un’immagine Docker, eseguire i test di avvio e documentare rilascio, log e ripristino. [Versionare il modello e monitorare i dati in ingresso](MATERIALI.md#ml-rilascio). |
| <a id="step-10-5"></a>**10.5 · Infrastruttura per ML** | Collegare CPU, GPU, memoria, rete e storage al carico di inferenza. Confrontare tempi e utilizzo delle risorse. |

<a id="area-04"></a>

## 4. SQL, NoSQL e data engineering

Trasformare dati grezzi in input riproducibili per un modello o per un report. Documentare la provenienza e controllare la qualità a ogni passaggio. [Materiali e prima esercitazione](MATERIALI.md#area-04) · [Tutte le risorse dell’area](RISORSE.md#fonti-04)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-11"></a>**11 · Database relazionali** | Scrivere e controllare query con join, aggregazioni e funzioni finestra. Leggere il piano di esecuzione. |
| <a id="step-12"></a>**12 · Analisi delle vendite** | Definire indicatori su dati e-commerce e verificare con query SQL che aggregazioni e denominatori siano corretti. |
| <a id="step-13"></a>**13 · NoSQL e pipeline dati** | Estrarre, trasformare e caricare documenti semi-strutturati. Validare schema, duplicati e valori mancanti. |

<a id="area-05"></a>

## 5. Deep learning, transformer, LLM e fine-tuning

Scegliere tra modello locale, modello via API e adattamento sui dati del compito. Confrontare qualità, memoria e tempi sullo stesso insieme di esempi. [Materiali e prima esercitazione](MATERIALI.md#area-05) · [Tutte le risorse dell’area](RISORSE.md#fonti-05)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-15"></a>**15 · Fondamenti e scelta dei modelli** | Studiare attenzione, tokenizzazione e inferenza. Confrontare piccoli modelli locali con Ollama e motivare una scelta. Verificare il recupero di un dato in contesti lunghi. [Transformer a profondità ricorrente e attenzione ibrida](MATERIALI.md#looped-transformers). |
| <a id="step-15-5"></a>**15.5 · Adattamento con Hugging Face** | Partire da una baseline e valutare SFT con LoRA o QLoRA. Approfondire DPO con dati di preferenza, distillazione e transfer learning per la visione. |

<a id="area-06"></a>

## 6. Applicazioni AI, prompting, strategia e adozione

Portare un modello linguistico dentro un’applicazione. Verificare le risposte e scegliere un caso d’uso per il quale benefici, costi e rischi siano misurabili. [Materiali e prima esercitazione](MATERIALI.md#area-06) · [Tutte le risorse dell’area](RISORSE.md#fonti-06)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-15-6"></a>**15.6 · Strategia e caso d’uso** | Formulare l’ipotesi di valore, confrontare alternative e scegliere una soglia per valutare il pilota. |
| <a id="step-16"></a>**16 · Integrazione di modelli via API** | Gestire timeout, limiti di richiesta, costi e risposte strutturate con esempi riproducibili. |
| <a id="step-17"></a>**17 · Prompt e valutazione** | Versionare i prompt, confrontarli sullo stesso campione e classificare gli errori. Verificare la priorità delle istruzioni e separare i comandi dai dati ricevuti. |
| <a id="step-14"></a>**14 · Estrazione strutturata e privacy** | Preparare un corpus sintetico, estrarre campi da testi e controllare validità dello schema e fedeltà all’originale. |
| <a id="step-18"></a>**18 · Applicazione di domande e risposte** | Collegare interfaccia e modello. Verificare le risposte su casi attesi, ambigui e fuori ambito. |
| <a id="step-18-5"></a>**18.5 · Adozione** | Definire responsabilità, valutazione del pilota e condizioni per estendere il servizio. |

<a id="area-07"></a>

## 7. Embeddings, ricerca e RAG

Recuperare passaggi pertinenti e usarli per rispondere con fonti. Misurare separatamente il recupero dei testi e la correttezza della risposta. [Materiali e prima esercitazione](MATERIALI.md#area-07) · [Tutte le risorse dell’area](RISORSE.md#fonti-07)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-19"></a>**19 · Ricerca semantica** | Confrontare ricerca lessicale BM25, vettoriale e ibrida. Misurare quante fonti pertinenti compaiono fra i primi risultati. |
| <a id="step-20"></a>**20 · Assistente documentale con fonti** | Dividere i documenti in passaggi, indicizzarli, riordinare i risultati e verificare citazioni, astensioni e permessi di accesso. [Riprendere un’importazione interrotta senza duplicare i passaggi](MATERIALI.md#rag-ripresa). |

<a id="area-08"></a>

## 8. Agenti, workflow e multimodalità

Passare da una singola chiamata a un modello a un flusso che usa strumenti, mantiene lo stato e può richiedere una decisione umana. [Materiali e prima esercitazione](MATERIALI.md#area-08) · [Tutte le risorse dell’area](RISORSE.md#fonti-08)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-21"></a>**21 · Agenti e flussi multimodali** | Modellare stato e strumenti con LangGraph. Verificare errori degli strumenti, recupero, intervento umano e limiti di latenza per testo, audio o immagini. [Calibrare la soglia per passare una richiesta a una persona](MATERIALI.md#agenti-soglia). Distinguere automazioni persistenti e decisioni affidate al modello. |

<a id="area-09"></a>

## 9. Produzione, LLMOps e sviluppo agentico su GitHub

Individuare regressioni prima del rilascio e ricostruire un errore in esecuzione con tracce, metriche e versioni dei componenti. [Materiali e prima esercitazione](MATERIALI.md#area-09) · [Tutte le risorse dell’area](RISORSE.md#fonti-09)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-22"></a>**22 · Valutazione e operazioni LLM** | Progettare il servizio, misurare qualità e costi, monitorare gli errori e predisporre un rilascio graduale con ripristino. |
| <a id="step-22-5"></a>**22.5 · Laboratorio NVIDIA** | Ripetere un esperimento di modello o applicazione su infrastruttura compatibile e documentare memoria, capacità e latenza. |
| <a id="step-25"></a>**25 · Agenti nel ciclo di sviluppo** | Scomporre un’attività in modifiche verificabili con revisione e controlli automatici su GitHub. |
| <a id="step-26"></a>**26 · Strumenti e protocollo MCP** | Dichiarare funzioni, permessi minimi e ambiente di esecuzione. Verificare quali azioni richiedono approvazione. |
| <a id="step-27"></a>**27 · Memoria, stato e valutazione** | Testare recupero del contesto, isolamento e regressioni tra versioni dell’agente. |
| <a id="step-28"></a>**28 · Orchestrazione di più agenti** | Definire passaggi di responsabilità, registri delle decisioni e condizioni di arresto. Il relativo percorso d’esame è descritto nel catalogo. |


Le cinque componenti della scheda 22 coprono l’intero servizio:

- <a id="step-22-a"></a>**22.A · Architettura applicativa.** Separare recupero, generazione, stato e controlli di accesso. Verificare che un flusso avviato da webhook riparta dopo un errore senza duplicare le operazioni.
- <a id="step-22-b"></a>**22.B · Ottimizzazione dell’inferenza.** Confrontare modelli, caching e batching usando costo, memoria e latenza. [Interpretare le misure di Inkling 2 Mini e Qwen4](MATERIALI.md#looped-transformers) alla luce delle condizioni di prova.
- <a id="step-22-c"></a>**22.C · Valutazione e test.** Eseguire casi di regressione e analizzare tracce e risposte errate. Dopo RAG e agenti, seguire [AI Evals Full Course, Marina Wyss](https://www.youtube.com/watch?v=yeigEJPhag0) e applicare i sette moduli alla suite del progetto. [Programma e materiali](MATERIALI.md#ai-evals-marina-wyss).
- <a id="step-22-d"></a>**22.D · Sicurezza, privacy ed etica.** Verificare permessi, provenienza dei dati e gestione degli output sensibili.
- <a id="step-22-e"></a>**22.E · Feedback degli utenti.** Trasformare segnalazioni riproducibili in casi di test e verificare le correzioni.

<a id="area-10"></a>

## 10. Portfolio, frontend e preparazione ai colloqui

Rendere i risultati ispezionabili da chi seleziona e da chi sviluppa. Una demo si accompagna a codice, istruzioni e limiti conosciuti. [Materiali e prima esercitazione](MATERIALI.md#area-10) · [Tutte le risorse dell’area](RISORSE.md#fonti-10)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-23"></a>**23 · Spiegazione delle scelte tecniche** | Presentare un caso di progettazione ML o LLM, gli errori osservati e le alternative considerate. |
| <a id="step-24"></a>**24 · Interfaccia per le demo** | Realizzare una demo web accessibile, collegata a un’API, e rendere riproducibile l’esempio dal README. |

<a id="area-11"></a>

## 11. Governance e gestione del ciclo di vita AI

Seguire dati, rischi e responsabilità dall’idea alla dismissione del sistema. [Materiali e prima esercitazione](MATERIALI.md#area-11) · [Tutte le risorse dell’area](RISORSE.md#fonti-11)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-29"></a>**29 · Governance dei sistemi AI** | Definire ruoli, controlli, criteri di riesame e prove raccolte durante il ciclo di vita. |

<a id="area-12"></a>

## 12. Cloud, GPU e training distribuito

Portare un carico di lavoro su una piattaforma scelta in base al progetto, misurarne i costi e documentarne il comportamento in caso di guasto. [Materiali e prima esercitazione](MATERIALI.md#area-12) · [Tutte le risorse dell’area](RISORSE.md#fonti-12)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-30"></a>**30 · ML e AI generativa nel cloud** | Confrontare i requisiti su AWS, Azure, Google Cloud e Databricks. Realizzare un rilascio riproducibile sulla piattaforma selezionata. |
| <a id="step-31"></a>**31 · Configurazione di un cluster GPU** | Verificare rete, storage e calcolo con controlli di salute e benchmark. |
| <a id="step-32"></a>**32 · Operazioni della piattaforma** | Osservare carichi, scheduling e colli di bottiglia. Documentare diagnosi e ripristino. |
| <a id="step-33"></a>**33 · Training distribuito** | Confrontare un esperimento multi-GPU con uno di riferimento e misurare qualità, memoria e scalabilità. |
| <a id="step-36"></a>**36 · Sistemi agentici distribuiti** | Sottoporre un servizio con più agenti a carico e guasti controllati e misurare il recupero. |

<a id="area-13"></a>

## 13. Edge AI, robotica e simulazione

Misurare cosa cambia quando si passa dal notebook a un dispositivo o a un ambiente simulato. [Materiali e prima esercitazione](MATERIALI.md#area-13) · [Tutte le risorse dell’area](RISORSE.md#fonti-13)

| Scheda | Risultato da verificare |
| --- | --- |
| <a id="step-34"></a>**34 · Inferenza sul dispositivo** | Misurare latenza, memoria e qualità su hardware con risorse limitate. |
| <a id="step-35"></a>**35 · Robotica e simulazione** | Costruire uno scenario riproducibile, anche con Isaac Lab. Descrivere i fallimenti e i limiti del passaggio dalla simulazione al mondo reale. OpenUSD approfondisce la rappresentazione delle scene. |

<a id="percorsi"></a>

## Orientamenti e portfolio

I quattro orientamenti collegano aree diverse attraverso lo stesso progetto.

| Orientamento | Domanda tecnica | Progetto previsto |
| --- | --- | --- |
| <a id="class-sage"></a>Sage · Modelli | Un adattamento migliora davvero la baseline? | Confronto tra piccoli modelli locali con Ollama e, in un esperimento distinto, fine-tuning con LoRA e dati di preferenza per DPO. |
| <a id="class-machinist"></a>Machinist · Sistemi | Dove si consumano tempo e risorse? | Tracce, cruscotto di qualità e costi, prove di regressione per un servizio AI. |
| <a id="class-strategist"></a>Strategist · Adozione | In quali condizioni conviene rilasciare il sistema? | Caso d’uso e piano di adozione collegati a una demo, con criteri di successo e responsabilità. |
| <a id="class-alchemist"></a>Alchemist · Applicazioni e agenti | Come si verifica una risposta o un’azione? | Assistente documentale con citazioni e applicazione multimodale con strumenti e supervisione umana. |

Per ogni progetto portfolio il README dovrà permettere di riprodurre almeno un esempio, confrontarlo con una baseline e riconoscere un caso di errore. Per un servizio si aggiungono misure di latenza e costo, modalità di monitoraggio e procedura di ripristino.

<a id="certificazioni"></a>

## Certificazioni e specializzazioni

Il catalogo collega gli obiettivi d’esame alle aree tecniche. Distingue la preparazione, le specializzazioni che dipendono dal progetto, gli attestati di corso e le credenziali con prova finale. Ogni voce rimanda al programma dell’ente che la rilascia. [Apri il catalogo delle certificazioni](CERTIFICAZIONI.md)

| Ambito | Programmi principali |
| --- | --- |
| Infrastruttura e operations | <a id="exam-nvidia-nca-aiio"></a>[NCA-AIIO](CERTIFICAZIONI.md#exam-nvidia-nca-aiio), <a id="exam-nvidia-ncp-aii"></a>[NCP-AII](CERTIFICAZIONI.md#exam-nvidia-ncp-aii), <a id="exam-nvidia-ncp-aio"></a>[NCP-AIO](CERTIFICAZIONI.md#exam-nvidia-ncp-aio) |
| Adozione e governance | <a id="exam-aws-aib-c01"></a>[AIB-C01](CERTIFICAZIONI.md#exam-aws-aib-c01), <a id="exam-iapp-aigp"></a>[AIGP](CERTIFICAZIONI.md#exam-iapp-aigp) |
| Modelli e applicazioni | <a id="exam-nvidia-nca-amad"></a>[NCA-AMAD](CERTIFICAZIONI.md#exam-nvidia-nca-amad), <a id="exam-nvidia-ncp-genl"></a>[NCP-GENL](CERTIFICAZIONI.md#exam-nvidia-ncp-genl) |
| Agenti e sviluppo software | <a id="exam-langchain-lcae"></a>[LangChain Certified Agent Engineer](CERTIFICAZIONI.md#exam-langchain-lcae), <a id="exam-github-gh600"></a>[GH-600](CERTIFICAZIONI.md#exam-github-gh600) |
