# Materiali e laboratori per le 13 aree

Per studiare una singola area, la tabella indica una risorsa da aprire e un risultato pratico da ottenere. Le attività sono proposte di studio. La [roadmap](./ai-engineer-roadmap.md) raccoglie la sequenza completa e i progetti pubblicati. Il [catalogo delle certificazioni](./CERTIFICAZIONI.md) descrive i percorsi d’esame.

## Da dove iniziare

| Area | Prima lettura o esercitazione | Prova pratica proposta |
| --- | --- | --- |
| <a id="area-01"></a>[01 · Python e ingegneria del software](./ai-engineer-roadmap.md#area-01) | Scrivere ed eseguire un primo test. [pytest](https://docs.pytest.org/en/stable/getting-started.html) | Creare un comando Python che validi un file. Coprire con test i dati validi, i campi mancanti e gli errori di formato. Eseguirlo anche in un container. |
| <a id="area-02"></a>[02 · Matematica, ML e dataset](./ai-engineer-roadmap.md#area-02) | Studiare come il preprocessing può far filtrare informazioni dai dati di test. [scikit-learn](https://scikit-learn.org/stable/common_pitfalls.html) | Riconoscere la lingua di brevi testi. Separare i dati prima dell’addestramento, confrontare il classificatore con una regola semplice e riportare gli errori per lingua. |
| <a id="area-03"></a>[03 · API, container e deploy](./ai-engineer-roadmap.md#area-03) | Seguire l’esempio per distribuire un servizio Python in Docker. [FastAPI](https://fastapi.tiangolo.com/deployment/docker/) | Esporre il classificatore tramite API. Verificare che un testo valido produca una previsione e che una richiesta malformata restituisca un errore comprensibile. |
| <a id="area-04"></a>[04 · SQL, NoSQL e data engineering](./ai-engineer-roadmap.md#area-04) | Provare join, aggregazioni e aggiornamenti su un database di esempio. [PostgreSQL](https://www.postgresql.org/docs/current/tutorial-sql.html) | Calcolare le vendite mensili da ordini e righe d’ordine. Riconciliare i totali e individuare duplicati o righe perse nella trasformazione. |
| <a id="area-05"></a>[05 · Deep learning, Transformer e LLM](./ai-engineer-roadmap.md#area-05) | Seguire un esempio di adattamento di un modello preaddestrato. [Hugging Face Transformers](https://huggingface.co/docs/transformers/training) | Valutare il modello di partenza e quello adattato sugli stessi esempi tenuti da parte. Registrare qualità, memoria richiesta e tempo di inferenza. |
| <a id="area-06"></a>[06 · Applicazioni AI, prompting e adozione](./ai-engineer-roadmap.md#area-06) | Definire i campi di una risposta strutturata. [Pydantic e JSON Schema](https://docs.pydantic.dev/latest/concepts/json_schema/) | Estrarre attività e scadenze da verbali sintetici. Verificare sia il formato sia la corrispondenza con il testo. Confrontare il tempo di revisione con il flusso manuale. |
| <a id="area-07"></a>[07 · Ricerca semantica e RAG](./ai-engineer-roadmap.md#area-07) | Esaminare come domande e documenti vengono rappresentati con vettori. [Sentence Transformers](https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html) | Confrontare ricerca per parole chiave e ricerca vettoriale su domande con fonti note. Nel passaggio al RAG, verificare che ogni citazione sostenga la risposta. |
| <a id="area-08"></a>[08 · Agenti, workflow e multimodalità](./ai-engineer-roadmap.md#area-08) | Confrontare un flusso con passaggi prefissati e un agente che sceglie quale strumento usare. [LangGraph](https://docs.langchain.com/oss/python/langgraph/workflows-agents) | Dare all’assistente due strumenti su dati di esempio. Provare una richiesta ambigua e uno strumento indisponibile. Verificare quando chiede aiuto o si ferma. |
| <a id="area-09"></a>[09 · Produzione, LLMOps e sviluppo su GitHub](./ai-engineer-roadmap.md#area-09) | Seguire una richiesta attraverso un servizio Python. [OpenTelemetry](https://opentelemetry.io/docs/languages/python/getting-started/) | Tracciare recupero documenti e chiamata al modello. Misurare qualità, costo e latenza. Eseguire i test di regressione a ogni modifica. [GitHub Actions per Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) |
| <a id="area-10"></a>[10 · Portfolio, frontend e colloqui](./ai-engineer-roadmap.md#area-10) | Scegliere cosa serve a chi apre un progetto per la prima volta. [Guida ai README di GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) | Preparare demo, istruzioni di avvio e un caso che mette il sistema in difficoltà. Far riprodurre l’esempio a un’altra persona e motivare una scelta architetturale. |
| <a id="area-11"></a>[11 · Governance e ciclo di vita](./ai-engineer-roadmap.md#area-11) | Applicare a un caso d’uso le funzioni Govern, Map, Measure e Manage. [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Per un assistente documentale, individuare chi può accedere alle fonti, chi verifica le risposte errate e quale controllo consente di sospendere il servizio. |
| <a id="area-12"></a>[12 · Cloud, GPU e training distribuito](./ai-engineer-roadmap.md#area-12) | Esaminare le alternative per distribuire l’addestramento. [PyTorch Distributed](https://docs.pytorch.org/tutorials/beginner/dist_overview.html) | Sullo stesso carico, confrontare il tempo per epoca e la memoria usata con una e più GPU. Esplicitare hardware, dimensione del batch e costo del confronto. |
| <a id="area-13"></a>[13 · Edge AI, robotica e simulazione](./ai-engineer-roadmap.md#area-13) | Esplorare ambienti e simulazione per robot. [NVIDIA Isaac Lab](https://isaac-sim.github.io/IsaacLab/main/index.html) | Definire il successo di un compito in simulazione. Ripeterlo con condizioni iniziali diverse e registrare i fallimenti. Per l’inferenza su dispositivo, misurare latenza e memoria sull’hardware scelto. |

## Moduli pratici su dati, modelli e agenti

I moduli si svolgono negli step indicati. Made With ML accompagna lo stesso classificatore di lingua dalla preparazione dei dati al rilascio. Gli altri laboratori estendono le prove sulle serie temporali, sull’indice documentale e sull’intervento umano.

| Quando | Materiali da aprire, in ordine | Risultato da conservare |
| --- | --- | --- |
| <a id="ml-dati"></a>[7.5 · Dopo lo schema dei dati](ai-engineer-roadmap.md#step-7-5) | **Made With ML** · [Testing, sezione dati](https://madewithml.com/courses/mlops/testing/) e [test di esempio](https://github.com/GokuMohandas/Made-With-ML/blob/main/tests/data/test_dataset.py) | Controlli automatici che individuino duplicati, etichette inattese e testi mancanti. |
| <a id="ml-serie-temporali"></a>[7.5 · Dopo regressione, SVM e suddivisione temporale](ai-engineer-roadmap.md#step-7-5) | **Microsoft ML for Beginners** · [21. Serie temporali](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/1-Introduction/README.md) → [22. ARIMA](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/2-ARIMA/README.md) → [23. SVR](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/3-SVR/README.md) | Sui consumi elettrici, confrontare previsione stagionale, ARIMA e SVR a un’ora sugli stessi istanti. Riportare l’errore assoluto medio per finestra. |
| <a id="ml-lingua"></a>[8 · Dopo il primo classificatore](ai-engineer-roadmap.md#step-8) | **Made With ML** · [Evaluation](https://madewithml.com/courses/mlops/evaluation/), [metriche per sottogruppi](https://github.com/GokuMohandas/Made-With-ML/blob/main/madewithml/evaluate.py) e [test comportamentali](https://github.com/GokuMohandas/Made-With-ML/blob/main/tests/model/test_behavioral.py) | Confrontare i modelli per lingua e lunghezza del testo. Verificare quali modifiche del testo dovrebbero lasciare invariata la lingua. |
| <a id="ml-rilascio"></a>[10 · Dopo il primo rilascio locale](ai-engineer-roadmap.md#step-10) | **Made With ML** · [Versioning](https://madewithml.com/courses/mlops/versioning/) → [Monitoring](https://madewithml.com/courses/mlops/monitoring/) | Risalire dal servizio alle versioni di codice, dati e modello. Simulare più testi brevi e verificare con esempi etichettati se la qualità peggiora. |
| <a id="rag-ripresa"></a>[20 · Dopo l’aggiornamento dell’indice](ai-engineer-roadmap.md#step-20) | **Agents Towards Production** · [Durable RAG Ingestion, §§ 1–5](https://github.com/NirDiamant/agents-towards-production/blob/aaf3a2c23175339af1b6b612bbed35e7a5ead199/tutorials/durable-rag-ingestion-inngest/README.md) e [notebook](https://github.com/NirDiamant/agents-towards-production/blob/aaf3a2c23175339af1b6b612bbed35e7a5ead199/tutorials/durable-rag-ingestion-inngest/durable_rag_ingestion_tutorial.ipynb) | Riprendere un’importazione e aggiornare un documento accorciato. Confrontare l’indice con una ricostruzione completa e contare gli embedding ricalcolati. |
| <a id="agenti-soglia"></a>[21 · Dopo il primo router](ai-engineer-roadmap.md#step-21) | **GenAI Agents** · [One-Step Decision Router](https://github.com/NirDiamant/GenAI_Agents/blob/263bf621682c51dadcf6efe9a5be1435ee6b9ae3/all_agents_tutorials/one_step_decision_router.ipynb) | Calibrare la confidenza, fissare una soglia e misurare su dati separati quante richieste sono gestite in automatico, con quale accuratezza e quante passano a una persona. |

Per Made With ML si adattano le prove al progetto locale. Il tutorial RAG usa embedding simulati nelle sezioni selezionate. Il notebook del router usa Banking77 e un modello locale. Per applicarlo a un altro dominio occorre ricalibrare la soglia su esempi pertinenti.

<a id="looped-transformers"></a>

## Profondità ricorrente e attenzione ibrida · Step 15 e 22.B

Dopo il Transformer di base, la generazione autoregressiva e la KV cache, leggere la [rassegna di Sebastian Raschka del 19 dicembre 2026](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4). Usare i due esperimenti per rispondere a domande diverse.

- **[Step 15](ai-engineer-roadmap.md#step-15) · Quali pesi si riusano?** Disegnare il blocco ripetuto di Inkling 2 Mini. A parità di profondità effettiva, confrontare pesi condivisi e strati distinti. Usare la [tabella 3 di Saunshi et al.](https://arxiv.org/pdf/2502.17416) per spiegare perché i risultati dipendono dal compito. Per Qwen4 distinguere lo stato ricorrente di Gated DeltaNet dall’attenzione sparsa.
- **[Step 22.B](ai-engineer-roadmap.md#step-22-b) · Quanto costa un passaggio?** Riusare i dati pubblicati. Calcolare i millisecondi per token per uno, due e tre passaggi di Inkling. Per Qwen4 confrontare memoria di picco e velocità con due modalità di caricamento della tabella di n-grammi. Annotare hardware, quantizzazione e condizioni di misura.

<a id="ai-evals-marina-wyss"></a>

## AI Evals Full Course — Area 9, Step 22.C

[Videolezione di Marina Wyss](https://www.youtube.com/watch?v=yeigEJPhag0) · [Guida ufficiale](https://www.marinawyss.com/blog/ai-evals-course) · [Repository degli esercizi](https://github.com/MarinaWyss/evaluating-ai-systems).

Il video dura **1:09:51**. Si studia integralmente dopo le basi Python/API, RAG e tool calling/agenti, prima di consolidare la suite di regressione del proprio progetto. Le valutazioni di base sui prompt rimangono già previste nell'Area 6.

| Modulo | Inizio | Cosa verificare |
| --- | --- | --- |
| Introduzione e **Why AI is hard to evaluate** | 00:00; modulo 03:16 | Definire successo e fallimento del caso d'uso. |
| **Error analysis** | 11:15 | Raggruppare errori a partire dalle tracce. |
| **The rubric and the eval suite** | 21:44 | Costruire rubrica, esempi annotati e controlli ripetibili. |
| **Component-level evals** | 31:43 | Distinguere errori di retrieval, risposta e tool calling. |
| **LLM judges you can trust** | 40:50 | Confrontare judge ed etichette umane; analizzare disaccordi e separare sviluppo e test. |
| **Multi-agent systems in production** | 50:36 | Analizzare routing, handoff e percorso complessivo. |
| **Improving the app** | 1:01:07 | Confrontare una modifica sugli stessi casi e controllare le regressioni. |

**Pratica:** seguire setup ed esercizi 1–12 del README, poi riusare i criteri sul RAG/agente già costruito. Conservare revisione del codice, configurazione, annotazioni e confronto prima/dopo. Gran parte del materiale usa tracce curate e log sintetici senza chiavi API. Le parti con chiamate reali, incluso il proprio judge, richiedono un modello e un budget; leggere una run registrata non dimostra l'esecuzione di una valutazione propria. Il titolo sulla domanda lavorativa del 2027 è promozionale. Metadati, capitoli e materiali associati sono stati consultati; il contenuto audiovisivo non è stato visionato integralmente.

## Percorsi che attraversano più aree

| Percorso | Come si collega ai laboratori |
| --- | --- |
| **Master in AI Development · ProfessionAI** | Python e container preparano il lavoro su ML e API. SQL e NoSQL alimentano i progetti sui dati. Transformer, LLM e agenti conducono alle applicazioni. DevOps e sviluppo web servono a distribuire il servizio e mostrarne una demo. [Programma pubblico](https://profession.ai/corsi/master-ai-development) |
| **DataCamp · Associate AI Engineer for Developers** | La selezione copre nove temi. Ingegneria del software in Python e Hugging Face introducono gli strumenti. API OpenAI, prompting e sviluppo di sistemi con le API servono a costruire applicazioni. Embeddings, database vettoriali con Pinecone e LangChain coprono recupero e orchestrazione. LLMOps collega test, rilascio e monitoraggio. [Percorso DataCamp](https://www.datacamp.com/tracks/associate-ai-engineer-for-developers) |
| **Summer AI Cup** | I fondamenti di machine learning confluiscono nel blocco del Master in Area 02. *Agentic AI Foundations* apre l’Area 08 dopo le basi su modelli, API e ricerca. Qui entrano strumenti, memoria e supervisione umana. |
| **King Programming** | Complessità, strutture dati e algoritmi aiutano a valutare un indice. Concorrenza, reti e architettura aiutano a spiegare i limiti di un servizio. Nei progetti si documenta quale scelta incide su correttezza, latenza o consumo di memoria. |
| **IBM Technology** | La serie *AI Models Explained* offre un riferimento concettuale per confrontare famiglie di modelli e strategie di addestramento. [Playlist IBM](https://www.youtube.com/playlist?list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0) |

Per i fondamenti universitari, **CS50 AI** introduce ricerca, rappresentazione della conoscenza e incertezza. **CS229** approfondisce la matematica dei modelli e la loro valutazione. **CS231n** accompagna il passaggio da dataset visivi a reti convoluzionali e transfer learning. La serie **DeepMind × UCL** introduce ricompense, funzioni di valore e policy prima dei laboratori di robotica. [Harvard CS50 AI](https://cs50.harvard.edu/ai/) · [Stanford CS229](https://cs229.stanford.edu/syllabus-spring2022.html) · [Stanford CS231n](https://cs231n.stanford.edu/2025/schedule.html) · [DeepMind × UCL, prima lezione](https://www.youtube.com/watch?v=TCCjZe0y4Qc)

## Laboratori avanzati e orientamenti

| Orientamento | Domanda da verificare con un laboratorio |
| --- | --- |
| **Sage · Modelli e valutazione** | Un modello più piccolo mantiene la qualità richiesta? Confrontare modello iniziale, adattamento LoRA e distillazione su esempi identici. [Laboratorio di distillazione PyTorch](https://docs.pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html) |
| **Machinist · Infrastruttura, edge e robotica** | Quanto cambia il comportamento quando si modifica l’ambiente? Comporre una scena con più livelli OpenUSD per controllare quali elementi variano tra gli esperimenti. [Tutorial OpenUSD](https://openusd.org/release/tut_usd_tutorials.html) |
| **Strategist · Adozione e governance** | Quando conviene introdurre il sistema? Per l’estrazione da verbali, misurare correzioni umane e tempo risparmiato. Stabilire con chi usa il servizio quali errori rendono inaccettabile il risultato. |
| **Alchemist · RAG e agenti affidabili** | Il sistema sa fermarsi quando le fonti sono insufficienti? Usare documenti pubblici, provare domande con e senza risposta e controllare il recupero dei passaggi separatamente dalla generazione. |
