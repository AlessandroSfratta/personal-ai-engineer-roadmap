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
