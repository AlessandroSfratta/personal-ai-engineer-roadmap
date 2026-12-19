# Indice delle risorse per area

Le risorse sono ordinate secondo le 13 aree della [roadmap](./ai-engineer-roadmap.md). I gruppi raccolgono la documentazione tecnica, i corsi, le letture di ricerca, i dataset e le esercitazioni usati nei relativi passaggi. Per un primo esercizio in ciascuna area puoi partire dai [laboratori guidati](./MATERIALI.md). Requisiti e pagine degli esami si trovano nel [catalogo delle certificazioni](./CERTIFICAZIONI.md).

I corsi commerciali possono richiedere un account o un acquisto. Per i laboratori NVIDIA DLI i titoli descrivono il tema previsto dalla roadmap. Il portale carica con JavaScript i dettagli di ciascuna unità. Le condizioni d’uso dei dataset si trovano presso la fonte collegata.

<a id="fonti-01"></a>
## 01 · Python e ingegneria del software

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-01)

- **Linguaggio e ambiente** · [Python for AI, Dave Ebbelaar](https://www.youtube.com/watch?v=ygXn5nV5qFc) · [corso Python di Datalumina](https://academy.datalumina.com/python) · [serie Building AI Agents](https://www.youtube.com/playlist?list=PL-Y17yukoyy0SupAJSPQYg_Lvre9Kt9EG) · [strutture dati Python](https://docs.python.org/3/tutorial/datastructures.html) · [Poetry](https://python-poetry.org/docs/managing-environments/) · [venv](https://docs.python.org/3/library/venv.html) · [tipi statici con mypy](https://mypy.readthedocs.io/en/stable/getting_started.html).
- **Pacchetti e collaborazione** · [creare un package Python](https://packaging.python.org/en/latest/tutorials/packaging-projects/) · [Workflow Git](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows) · [pre-commit](https://pre-commit.com/) · [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) · [costruire ed eseguire un container Docker](https://docs.docker.com/get-started/tutorials/run-an-app/) · [mappa visuale di un repository pubblico con GitDiagram](https://gitdiagram.com/).
- **Verifiche automatiche** · [Software Engineering Principles in Python](https://www.datacamp.com/courses/software-engineering-principles-in-python) · [primi test con pytest](https://docs.pytest.org/en/stable/getting-started.html) · [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/) · [integrazione continua](https://docs.github.com/en/actions/get-started/continuous-integration) · [test Python con GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) · [cache delle dipendenze](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching).
- **Affidabilità** · [Python logging](https://docs.python.org/3/howto/logging.html) · [Python asyncio](https://docs.python.org/3/library/asyncio-task.html) · [Timeout, retry e backoff — AWS](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · [software engineering e revisione del lavoro con l’AI](https://www.freecodecamp.org/news/the-new-definition-of-software-engineering-in-the-age-of-ai/).
- **Approfondimenti e applicazioni** · [The Art of Computer Programming, Donald Knuth](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) · [Structure and Interpretation of Computer Programs, MIT Press](https://mitpress.mit.edu/9780262510875/structure-and-interpretation-of-computer-programs/) · [Clean Code, scheda editore](https://www.pearson.com/en-us/subject-catalog/p/redirected-product/P200000009044/9780132350884) · [The Pragmatic Programmer, scheda editore](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) · [sensori e dati nei wearable](https://www.freecodecamp.org/news/how-sensors-collect-process-and-track-data-in-wearables/) · [analisi di documenti con Python](https://www.freecodecamp.org/news/python-resume-screening-system/).

<a id="fonti-02"></a>
## 02 · Matematica, machine learning e dataset

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-02)

- **Made With ML · qualità e comportamento** · [test sui dati](https://madewithml.com/courses/mlops/testing/) · [esempi di controlli](https://github.com/GokuMohandas/Made-With-ML/blob/main/tests/data/test_dataset.py) · [valutazione](https://madewithml.com/courses/mlops/evaluation/) · [metriche per sottogruppi](https://github.com/GokuMohandas/Made-With-ML/blob/main/madewithml/evaluate.py) · [test sul modello](https://github.com/GokuMohandas/Made-With-ML/blob/main/tests/model/test_behavioral.py).
- **Microsoft ML for Beginners · serie temporali** · [21. Struttura e stagionalità](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/1-Introduction/README.md) · [22. ARIMA](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/2-ARIMA/README.md) · [23. SVR](https://github.com/microsoft/ML-For-Beginners/blob/main/7-TimeSeries/3-SVR/README.md).
- **Algebra, probabilità e intuizione geometrica** · [MIT 18.06, algebra lineare](https://www.youtube.com/playlist?list=PLE7DDD91010BC51F8) · [Harvard Stat 110, probabilità](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo) · [vettori](https://www.youtube.com/watch?v=fNk_zzaMoSs) · [introduzione alle reti neurali](https://www.youtube.com/watch?v=aircAruvnKk) · [algebra lineare con 3Blue1Brown](https://www.3blue1brown.com/?topic=linear-algebra) · [videolezioni StatQuest](https://statquest.org/video_index.html).
- **Canali di matematica applicata e reti neurali** · [3Blue1Brown](https://www.youtube.com/channel/UCYO_jab_esuFRV4b17AJtAw) · [Steve Brunton](https://www.youtube.com/@Eigensteve) · [Welch Labs](https://www.youtube.com/channel/UConVfxXodg78Tzh5nNu85Ew).
- **CS50 AI · ricerca e conoscenza** · [CS50 AI con Python](https://cs50.harvard.edu/ai/) · [lezioni video CS50 AI](https://www.youtube.com/playlist?list=PLhQjrBD2T381PopUTYtMSstgk-hsTGkVm) · [lezione sulla ricerca](https://cs50.harvard.edu/ai/weeks/0/) · [esercizi sui grafi e sui giochi](https://cs50.harvard.edu/ai/projects/0/) · [lezione sulla conoscenza](https://cs50.harvard.edu/ai/weeks/1/) · [esercizi sulla logica](https://cs50.harvard.edu/ai/projects/1/).
- **CS50 AI · probabilità e vincoli** · [lezione sull’incertezza](https://cs50.harvard.edu/ai/weeks/2/) · [esercizi sul ragionamento probabilistico](https://cs50.harvard.edu/ai/projects/2/) · [lezione sull’ottimizzazione](https://cs50.harvard.edu/ai/weeks/3/) · [esercizio sui vincoli](https://cs50.harvard.edu/ai/projects/3/).
- **Stanford · teoria del ML e visione artificiale** · [programma CS229, Spring 2022](https://cs229.stanford.edu/syllabus-spring2022.html) · [lezioni Stanford CS229](https://www.youtube.com/playlist?list=PLoROMvodv4rNyWOpJg_Yh4NSqI4Z4vOYy) · [dispense ufficiali CS229](https://cs229.stanford.edu/lectures-spring2022/main_notes.pdf) · [programma CS231n, Spring 2025](https://cs231n.stanford.edu/2025/schedule.html) · [lezioni Stanford CS231n](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16).
- **Confronto fra modelli** · [regressione logistica](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) · [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) · [XGBoost con interfaccia scikit-learn](https://xgboost.readthedocs.io/en/stable/python/sklearn_estimator.html) · [bias e varianza](https://www.youtube.com/watch?v=EuBBz3bI-aA) · [validazione incrociata](https://www.youtube.com/watch?v=fSytzGwwBVw) · [cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html).
- **Preparazione, etichettatura e controllo dei dati** · [prevenire il data leakage](https://scikit-learn.org/stable/common_pitfalls.html) · [pipeline di preprocessing](https://scikit-learn.org/stable/modules/compose.html) · [StratifiedGroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedGroupKFold.html) · [funzioni di etichettatura con Snorkel](https://snorkelproject.org/use-cases/01-spam-tutorial/) · [annotare dati con Label Studio](https://labelstud.io/guide/quick_start) · [generazione di dati sintetici con OpenAI](https://developers.openai.com/cookbook/examples/sdg1).
- **Laboratori su dati tabellari e immagini** · [UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease) · [Previsione del diabete con Python, Siddhardhan](https://www.youtube.com/watch?v=xUE7SjVx9bQ) · [Sign Language MNIST](https://www.kaggle.com/datasets/datamunge/sign-language-mnist) · [preprocessing di immagini con OpenCV](https://www.freecodecamp.org/news/how-to-preprocess-medical-images-for-machine-learning/) · [addestrare una CNN in PyTorch](https://docs.pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html) · [PyTorch in One Hour](https://sebastianraschka.com/teaching/pytorch-1h/).
- **Identificazione della lingua** · [identificazione della lingua con fastText](https://fasttext.cc/docs/en/language-identification.html).

<a id="fonti-03"></a>
## 03 · API, container e messa in produzione ML

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-03)

- **Made With ML · rilascio di Language ID** · [versioni di codice, dati e modello](https://madewithml.com/courses/mlops/versioning/) · [monitoraggio e variazioni nella distribuzione dei dati](https://madewithml.com/courses/mlops/monitoring/).
- **API, tipi e validazione** · [tutorial FastAPI](https://fastapi.tiangolo.com/tutorial/) · [modelli Pydantic](https://pydantic.dev/docs/validation/latest/concepts/models/) · [Pydantic in Python](https://www.youtube.com/watch?v=XIdQ6gO3Anc) · [videolezioni FastAPI](https://www.youtube.com/playlist?list=PL-osiE80TeTsak-c-QsVeg0YYG_0TeyXI) · [validazione con Pydantic](https://docs.pydantic.dev/latest/concepts/validators/) · [progettazione e versionamento API](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design).
- **Deploy e interfaccia di prova** · [FastAPI con Docker](https://fastapi.tiangolo.com/deployment/docker/) · [servizio Python su Cloud Run](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service) · [documentazione Streamlit](https://docs.streamlit.io) · [moduli di input in Streamlit](https://docs.streamlit.io/develop/concepts/architecture/forms).
- **Osservabilità del servizio** · [introduzione a MLOps](https://www.youtube.com/watch?v=e1rl1DYfPy4) · [metriche con Prometheus](https://prometheus.io/docs/introduction/first_steps/) · [visualizzazione con Grafana](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/).
- **Sistemi ML e hardware** · [Machine Learning Systems, vol. I](https://mlsysbook.ai/vol1/) · [introduzione ai sistemi ML](https://mlsysbook.ai/vol1/01_introduction/01_introduction.html) · [accelerazione hardware](https://mlsysbook.ai/vol1/11_hw_acceleration/11_hw_acceleration.html) · [fondamenti di infrastruttura e operazioni AI, NVIDIA/Coursera](https://www.coursera.org/learn/ai-infrastructure-operations-fundamentals).

<a id="fonti-04"></a>
## 04 · SQL, NoSQL e data engineering

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-04)

- **Archivi, query e comunicazione dei dati** · [SQL con PostgreSQL](https://www.postgresql.org/docs/current/tutorial-sql.html) · [piani di esecuzione con PostgreSQL](https://www.postgresql.org/docs/current/using-explain.html) · [validazione degli schemi in MongoDB](https://www.mongodb.com/docs/manual/core/schema-validation/) · [progettare dashboard con Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/service-dashboards-design-tips).

<a id="fonti-05"></a>
## 05 · Deep learning, Transformer, LLM e fine-tuning

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-05)

- **Dalle reti neurali al Transformer** · [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [serie Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) · [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · [storia del Transformer](https://www.freecodecamp.org/news/the-paper-that-created-modern-ai-the-story-behind-the-transformer/) · [The Paper That Created Modern AI, freeCodeCamp](https://www.youtube.com/watch?v=jIo2ccqPnLQ) · [introduzione ai LLM, Andrej Karpathy](https://www.youtube.com/watch?v=zjkBMFhNj_g).
- **Profondità ricorrente e attenzione ibrida** · [Rassegna di Raschka su Inkling e Qwen4](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4) · [Saunshi et al., ICLR 2025, tabella 3](https://arxiv.org/pdf/2502.17416) · [Consegna in due fasi](MATERIALI.md#looped-transformers).
- **Modelli linguistici e capacità di calcolo** · [Build a Large Language Model (From Scratch)](https://sebastianraschka.com/llms-from-scratch/) · [codice del libro di Sebastian Raschka](https://github.com/rasbt/LLMs-from-scratch) · [costruire un LLM, lezioni di Sebastian Raschka](https://www.youtube.com/playlist?list=PLTKMiZHVd_2IIEsoJrWACkIxLRdfMlw11) · [annuncio di fondazione di OpenAI](https://openai.com/index/introducing-openai/) · [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) · [introduzione a NeuroAI, Stanford](https://cs375.stanford.edu/lectures/2026/lecture1_intro.pdf).
- **Confronti, valutazione e lettura dei paper** · [HELM](https://github.com/stanford-crfm/helm) · [Evaluation Harness di EleutherAI](https://github.com/EleutherAI/lm-evaluation-harness) · [apprendimento da feedback umano](https://huggingface.co/blog/rlhf) · [Yannic Kilcher](https://www.youtube.com/@YannicKilcher) · [Umar Jamil](https://www.youtube.com/@umarjamilai).
- **Modelli aperti e infrastruttura locale** · [modelli in locale con Ollama e LM Studio](https://www.udemy.com/course/running-open-llms-locally-practical-guide/) · [assistente didattico locale con MedGemma](https://www.freecodecamp.org/news/build-your-own-healthcare-ai-assistant-with-medgemma-ollama-and-open-webui/) · [scheda tecnica MedGemma 1](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card-v1) · [documentazione Google Health AI](https://developers.google.com/health-ai-developer-foundations/medgemma) · [MedGemma su Ollama](https://ollama.com/library/medgemma) · [avvio di Open WebUI](https://docs.openwebui.com/getting-started/quick-start/) · [modalità offline di Open WebUI](https://docs.openwebui.com/tutorials/maintenance/offline-mode/).
- **Hugging Face e addestramento supervisionato** · [Working with Hugging Face](https://www.datacamp.com/courses/working-with-hugging-face) · [fine-tuning con Transformers](https://huggingface.co/docs/transformers/training) · [tokenizzazione con Transformers](https://huggingface.co/docs/transformers/main_classes/tokenizer) · [supervised fine-tuning con TRL](https://huggingface.co/docs/trl/sft_trainer) · [Hugging Face smol-course](https://huggingface.co/learn/smol-course/unit1/1) · [visualizzare un modello pubblico con HF Viewer](https://hfviewer.com/).
- **Adattamento con pochi parametri** · [Hugging Face PEFT](https://huggingface.co/docs/peft/index) · [primo adattamento con PEFT](https://huggingface.co/docs/peft/quicktour) · [LoRA in PEFT](https://huggingface.co/docs/peft/main/package_reference/lora) · [esperimenti con LoRA, Sebastian Raschka](https://www.youtube.com/watch?v=rgmJep4Sba4) · [quantizzazione in PEFT](https://huggingface.co/docs/peft/developer_guides/quantization) · [ottimizzazione delle preferenze con TRL](https://huggingface.co/docs/trl/dpo_trainer).
- **Strumenti di addestramento e compressione** · [combinazione di modelli con MergeKit](https://github.com/arcee-ai/mergekit) · [addestramento con Axolotl](https://docs.axolotl.ai/docs/getting-started.html) · [fine-tuning con Unsloth](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide) · [ambienti di esempio NVIDIA Brev](https://github.com/brevdev/launchables) · [distillazione spiegata da freeCodeCamp](https://www.freecodecamp.org/news/what-is-model-distillation-a-guide-for-developers/) · [distillazione con PyTorch](https://docs.pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html).
- **Laboratori di visione artificiale** · [transfer learning in PyTorch](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) · [classificazione di immagini con TensorFlow, Knowledge Doctor](https://www.youtube.com/watch?v=tAvZVPmdSEk) · [classificazione di immagini con deep learning, Abhishek Thakur](https://www.youtube.com/watch?v=WaCFd-vL4HA) · [EfficientNet-B0](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.efficientnet_b0.html).
- **Dataset e modelli di visione** · [scheda del dataset DFDC](https://ai.meta.com/datasets/dfdc/) · [dati della Deepfake Detection Challenge](https://www.kaggle.com/c/deepfake-detection-challenge/data) · [dataset di segmentazione MRI](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation) · [architettura U-Net](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/) · [implementazione PyTorch di U-Net](https://github.com/mateuszbuda/brain-segmentation-pytorch).

<a id="fonti-06"></a>
## 06 · Applicazioni AI, prompting, strategia e adozione

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-06)

- **API, prompt e applicazioni** · [Working with the OpenAI API](https://www.datacamp.com/courses/working-with-the-openai-api) · [Prompt Engineering with the OpenAI API](https://www.datacamp.com/courses/prompt-engineering-with-the-openai-api/) · [Developing AI Systems with the OpenAI API](https://www.datacamp.com/courses/developing-ai-systems-with-the-openai-api) · [gestione dei limiti delle API](https://platform.openai.com/docs/guides/rate-limits) · [operazioni idempotenti](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
- **Esperimenti con i prompt** · [test di prompt con Promptfoo](https://www.promptfoo.dev/docs/intro/) · [versionamento dei prompt con Langfuse](https://langfuse.com/docs/prompt-management/overview) · [prompt caching](https://platform.openai.com/docs/guides/prompt-caching) · [cache semantica con Redis](https://redis.io/docs/latest/develop/ai/redisvl/api/cache/).
- **Estrazione e sintesi di testo** · [trascrizione e analisi di testo con Python, AssemblyAI](https://www.youtube.com/watch?v=wgsMZAnFXK8) · [summarization con Transformers](https://huggingface.co/docs/transformers/tasks/summarization) · [anonimizzazione con Microsoft Presidio](https://github.com/microsoft/presidio).
- **Formazione sulla strategia AI** · [piano formativo AWS Skill Builder](https://skillbuilder.aws/learning-plan/TSP9R1XQ6P/aws-ai-business-strategist-learning-plan/BDE88AHVZN) · [guida AWS AIB-C01](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) · [fondamenti e alfabetizzazione AI](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain1.html) · [strategia e valore](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain2.html) · [AI Leadership, OpenAI Academy](https://academy.openai.com/public/courses/ai-leadership-kaf7k).
- **Governance, cambiamento e adozione** · [governance e AI responsabile](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain3.html) · [adozione e cambiamento organizzativo](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01-domain4.html) · [Building AI-fluent organizations](https://academy.claude.com/tutorials/building-ai-fluent-organizations) · [Building effective human-agent teams](https://academy.claude.com/courses/building-effective-human-agent-teams).

<a id="fonti-07"></a>
## 07 · Embeddings, ricerca e RAG

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-07)

- **Agents Towards Production · aggiornamento dell’indice** · [Durable RAG Ingestion, sezioni 1–5](https://github.com/NirDiamant/agents-towards-production/blob/aaf3a2c23175339af1b6b612bbed35e7a5ead199/tutorials/durable-rag-ingestion-inngest/README.md) · [notebook con simulazione del guasto](https://github.com/NirDiamant/agents-towards-production/blob/aaf3a2c23175339af1b6b612bbed35e7a5ead199/tutorials/durable-rag-ingestion-inngest/durable_rag_ingestion_tutorial.ipynb).
- **Embeddings e database vettoriali** · [Introduction to Embeddings with the OpenAI API](https://www.datacamp.com/courses/introduction-to-embeddings-with-the-openai-api) · [Building AI Applications with Pinecone](https://www.datacamp.com/courses/building-ai-applications-with-pinecone) · [Developing LLM Applications with LangChain](https://www.datacamp.com/courses/developing-llm-applications-with-langchain) · [Word2Vec ed embedding](https://www.youtube.com/watch?v=viZrOnJclY0).
- **Sistemi di domande e risposte** · [RAG locale su PDF](https://www.youtube.com/watch?v=2TJxpyO3ei4) · [introduzione al RAG](https://www.youtube.com/watch?v=fZM3oX4xEyg) · [laboratorio RAG con LangChain](https://www.youtube.com/watch?v=o126p1QN_RI) · [IBM RAG and Agentic AI](https://www.coursera.org/professional-certificates/ibm-rag-and-agentic-ai).
- **Recupero e riordinamento dei passaggi** · [suddivisione dei documenti con LangChain](https://docs.langchain.com/oss/python/integrations/splitters/index) · [metriche per il recupero dei documenti](https://www.sbert.net/docs/package_reference/sentence_transformer/evaluation.html) · [reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) · [reranking con Cohere](https://docs.cohere.com/docs/rerank-overview) · [HyDE](https://arxiv.org/abs/2212.10496).

<a id="fonti-08"></a>
## 08 · Agenti, workflow e multimodalità

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-08)

- **GenAI Agents · decisioni del router** · [One-Step Decision Router](https://github.com/NirDiamant/GenAI_Agents/blob/263bf621682c51dadcf6efe9a5be1435ee6b9ae3/all_agents_tutorials/one_step_decision_router.ipynb) per calibrare la confidenza e valutare il passaggio a una persona.
- **Scegliere tra workflow e agenti** · [Building effective agents, Anthropic](https://www.anthropic.com/research/building-effective-agents) · [Agentic AI, DeepLearning.AI](https://www.deeplearning.ai/courses/agentic-ai/) · [Introduction to LangChain con Python](https://academy.langchain.com/courses/foundation-introduction-to-langchain-python) · [Introduction to Deep Agents](https://academy.langchain.com/courses/foundation-introduction-to-deepagents) · [workflow e agenti in LangGraph](https://docs.langchain.com/oss/python/langgraph/workflows-agents).
- **Stato, strumenti e coordinamento** · [grafi e instradamento con LangGraph](https://docs.langchain.com/oss/python/langgraph/graph-api) · [gestione dei guasti con LangGraph](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) · [agenti multipli con LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent) · [persistenza e checkpoint](https://docs.langchain.com/oss/python/langgraph/persistence).
- **Laboratori e valutazione degli agenti** · [tutorial LangGraph](https://www.youtube.com/watch?v=1w5cCXlh7JQ) · [introduzione pratica agli agenti, Marina Wyss](https://www.youtube.com/watch?v=sNvuH-iTi4c) · [benchmark AgentBench](https://github.com/THUDM/AgentBench) · [costruire un agente vocale](https://www.freecodecamp.org/news/how-to-build-a-voice-ai-agent-using-open-source-tools/).
- **Pianificazione, ragionamento e decisioni** · [ReAct](https://arxiv.org/abs/2210.03629) · [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) · [Tree of Thoughts](https://arxiv.org/abs/2305.10601) · [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091) · [teoria dei giochi, Yale](https://www.youtube.com/playlist?list=PL6EF60E1027E1A10B) · [Game Theory 101, William Spaniel](https://www.youtube.com/playlist?list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo).

<a id="fonti-09"></a>
## 09 · Produzione, LLMOps e sviluppo agentico su GitHub

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-09)

- **AI Evals Full Course — Marina Wyss** · [Video completo, 1:09:51](https://www.youtube.com/watch?v=yeigEJPhag0) · [guida dell'autrice](https://www.marinawyss.com/blog/ai-evals-course) · [repository con esercizi](https://github.com/MarinaWyss/evaluating-ai-systems). Sette moduli su error analysis, rubriche, componenti, LLM judge, multi-agent e miglioramento; dopo RAG e tool calling, nello Step 22.C. [Programma e prove proposte](MATERIALI.md#ai-evals-marina-wyss). Le tracce predisposte sono materiale didattico; una valutazione eseguita sul proprio sistema richiede una prova separata.

- **Valutazione degli agenti e dei modelli** · [LLMOps Concepts](https://www.datacamp.com/courses/llmops-concepts) · [Improving Agents with Evals](https://academy.langchain.com/courses/building-reliable-agents) · [monitoraggio in produzione con LangSmith](https://academy.langchain.com/courses/production-monitoring) · [deploy con LangSmith Agent Server](https://academy.langchain.com/courses/langsmith-deployment) · [calibrazione delle probabilità](https://scikit-learn.org/stable/modules/calibration.html) · [valutare agenti, Sayash Kapoor](https://www.youtube.com/watch?v=d5EltXhbcfA).
- **Benchmark e monitoraggio** · [benchmark TruthfulQA](https://github.com/sylinrl/TruthfulQA) · [dataset ToxiGen](https://github.com/microsoft/TOXIGEN) · [osservabilità in LangSmith](https://docs.langchain.com/langsmith/observability).
- **Ottimizzazione dell’inferenza** · [quantizzazione con Hugging Face](https://www.deeplearning.ai/courses/quantization-fundamentals) · [servire modelli con vLLM](https://docs.vllm.ai/en/latest/serving/online_serving/) · [ottimizzazione dell’inferenza, Mark Moyou](https://www.youtube.com/watch?v=9tvJ_GYJA-o).
- **Sicurezza applicativa e trattamento dei dati** · [guardrail per applicazioni AI](https://www.freecodecamp.org/news/how-to-build-production-grade-ai-guardrails-for-enterprise-applications-a-practical-guide/) · [prevenzione della prompt injection, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) · [autorizzazione, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [gestione dei segreti, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [documentazione Presidio](https://presidio.dataprivacystack.org/) · [de-identificazione locale di immagini con MCP](https://www.freecodecamp.org/news/build-a-privacy-first-medical-image-de-identification-agent/).
- **Sviluppo agentico su GitHub** · [fondamenti degli agenti su GitHub](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/) · [architettura degli agenti e ciclo di sviluppo](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/) · [guida di studio GH-600](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600) · [strumenti, MCP e ambienti di esecuzione](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/) · [documentazione GitHub Copilot](https://docs.github.com/en/copilot).
- **Configurazione e revisione del lavoro** · [configurare agenti personalizzati](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents) · [agente per pianificare l’implementazione](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents#implementation-planner) · [GitHub Copilot SDK](https://github.com/microsoft/copilot-sdk) · [memoria di Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory) · [analisi statica su GitHub](https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning) · [uso responsabile degli agenti](https://docs.github.com/en/copilot/responsible-use/agents) · [Claude Code, introduzione Anthropic](https://www.youtube.com/watch?v=6eBSHbLKuN0).
- **MCP e integrazioni autorizzate** · [specifica MCP](https://modelcontextprotocol.io/specification/latest) · [autorizzazione in MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [server MCP di GitHub](https://github.com/github/github-mcp-server) · [controllare i server MCP ammessi](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist) · [configurare il registro MCP](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry) · [accesso controllato ad API interne con MCP](https://www.freecodecamp.org/news/how-to-give-ai-agent-safe-access-internal-api-mcp/) · [MCP per sviluppatori Python](https://www.youtube.com/watch?v=5xqFjh56AwM).
- **Caso applicativo sulla qualità dei dati** · [validazione dei dati e instradamento con MCP](https://www.freecodecamp.org/news/how-to-stop-an-ai-agent-from-inventing-nigerian-postcodes/) · [documentazione del caso sui codici postali](https://nipost.gov.ng/what-is-the-new-alphanumeric-postcode/) · [codice del laboratorio sulla validazione](https://github.com/lakshmi-mahabaleshwara/aegis).
- **Laboratorio NVIDIA DLI** · [sviluppo di modelli e applicazioni AI](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+C-FX-30+V1).

<a id="fonti-10"></a>
## 10 · Portfolio, frontend e preparazione ai colloqui

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-10)

- **Pubblicare una demo riproducibile** · [React Quick Start](https://react.dev/learn) · [Vite e React su Vercel](https://vercel.com/docs/frameworks/frontend/vite) · [Express su Vercel](https://vercel.com/docs/frameworks/backend/express) · [primi passi con Streamlit](https://docs.streamlit.io/get-started) · [CS50 Web Programming](https://pll.harvard.edu/course/cs50s-web-programming-python-and-javascript).
- **Preparare la discussione tecnica** · [discussione di domande da colloquio sugli LLM](https://www.youtube.com/watch?v=UifWm9h96Ec).

<a id="fonti-11"></a>
## 11 · Governance e gestione del ciclo di vita AI

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-11)

- **Ruoli, rischi e riferimenti normativi** · [formazione AIGP di IAPP](https://iapp.org/train/aigp-training) · [testo del GDPR su EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) · [quadro normativo europeo sull’AI](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai).

<a id="fonti-12"></a>
## 12 · Cloud, GPU e training distribuito

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-12)

- **Infrastruttura, rete e training** · [Machine Learning Systems, vol. II](https://mlsysbook.ai/vol2/) · [infrastruttura di calcolo](https://mlsysbook.ai/vol2/02_compute_infrastructure/02_compute_infrastructure.html) · [reti per cluster](https://mlsysbook.ai/vol2/03_network_fabrics/03_network_fabrics.html) · [training distribuito](https://mlsysbook.ai/vol2/06_distributed_training/06_distributed_training.html) · [analisi delle prestazioni](https://mlsysbook.ai/vol2/09_performance_engineering/09_performance_engineering.html).
- **Laboratori NVIDIA DLI per GPU e agenti distribuiti** · [aggiungere conoscenza ai LLM](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+C-FX-26+V1) · [parallelismo dei modelli](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+C-FX-07+V1) · [profiling con Nsight](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+S-AC-03+V2) · [sviluppo di applicazioni agentiche](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+S-FX-41+V1) · [valutazione di RAG e ricerca semantica](https://learn.nvidia.com/courses/course-detail?course_id=course-v1%3ADLI+S-FX-32+V1).

<a id="fonti-13"></a>
## 13 · Edge AI, robotica e simulazione

[Obiettivi e schede dell’area](./ai-engineer-roadmap.md#area-13)

- **Inferenza sul dispositivo** · [LLM e VLM su Jetson](https://www.jetson-ai-lab.com/tutorials/genai-on-jetson-llms-vlms/) · [benchmark su Jetson](https://www.jetson-ai-lab.com/tutorials/genai-benchmarking/) · [laboratori Jetson AI Lab](https://www.jetson-ai-lab.com/tutorials/).
- **Simulatori, robotica e sistemi di coordinate** · [catalogo NVIDIA Physical AI](https://docs.nvidia.com/learning/physical-ai/robotics.html) · [primi passi con Isaac Sim](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-sim/latest/index.html) · [primi passi con Isaac Lab](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/index.html) · [primi passi con Isaac ROS](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-ros/latest/index.html) · [tutorial ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Tutorials.html) · [tutorial tf2](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html) · [introduzione a OpenUSD](https://docs.nvidia.com/learn-openusd/latest/stage-setting/index.html).
- **Reinforcement learning** · [serie DeepMind × UCL](https://www.youtube.com/playlist?list=PLqYmG7hTraZDVH599EItlEWsUOsJbAodm) · [prima lezione di reinforcement learning](https://www.youtube.com/watch?v=TCCjZe0y4Qc) · [slide introduttive DeepMind × UCL](https://storage.googleapis.com/deepmind-media/UCL%20x%20DeepMind%202021/Lecture%201%20-%20introduction.pdf).

## IBM Technology · AI Models Explained

La serie introduce gli argomenti ripresi nei laboratori, dai modelli ai dati fino agli agenti e alla loro valutazione. [AI Models Explained, IBM Technology](https://www.youtube.com/playlist?list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0).

<details>
<summary>Apri i 44 episodi in ordine di playlist</summary>

1. [AI Model vs Agentic Harness: What Actually Drives AI](https://www.youtube.com/watch?v=ZELPNFXJ4_o&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=1)
2. [What Is AI Model Collapse? Why AI Could Forget Reality](https://www.youtube.com/watch?v=uhWFLmr7xao&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=2)
3. [What Are Large Database Models? AI for SQL Data](https://www.youtube.com/watch?v=uU1EP9_4qBU&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=3)
4. [Why AI Models Pause to Think: Test Time Compute Explained](https://www.youtube.com/watch?v=DAlC8mL5ZlI&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=4)
5. [What is Multimodal AI? How LLMs Process Text, Images, and More](https://www.youtube.com/watch?v=J51oZYcNvP8&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=5)
6. [LLM Compression Explained: Build Faster, Efficient AI Models](https://www.youtube.com/watch?v=wIXr22QTEHg&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=6)
7. [What is Prompt Caching? Optimize LLM Latency with AI Transformers](https://www.youtube.com/watch?v=u57EnkQaUTY&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=7)
8. [LLM vs. SLM vs. FM: Choosing the Right AI Model](https://www.youtube.com/watch?v=AVQzG2MY858&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=8)
9. [LLM‑D Explained: Building Next‑Gen AI with LLMs, RAG & Kubernetes](https://www.youtube.com/watch?v=CNKGgOphAPM&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=9)
10. [What Are Large Reasoning Models (LRMs)? Smarter AI Beyond LLMs](https://www.youtube.com/watch?v=enLbj0igyx4&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=10)
11. [Can You Trust an AI to Judge Fairly? Exploring LLM Biases](https://www.youtube.com/watch?v=dAE7OFm9oek&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=11)
12. [LLM as a Judge: Scaling AI Evaluation Strategies](https://www.youtube.com/watch?v=trfUBIDeI1Y&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=12)
13. [RAG vs. CAG: Solving Knowledge Gaps in AI Models](https://www.youtube.com/watch?v=HdafI0t3sEY&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=13)
14. [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=14)
15. [Build a Large Language Model AI Chatbot using Retrieval Augmented Generation](https://www.youtube.com/watch?v=XctooiH0moI&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=15)
16. [Scaling AI Model Training and Inferencing Efficiently with PyTorch](https://www.youtube.com/watch?v=85RfazjDPwA&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=16)
17. [What is PyTorch? (Machine/Deep Learning)](https://www.youtube.com/watch?v=fJ40w_2h8kk&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=17)
18. [Why Are There So Many Foundation Models?](https://www.youtube.com/watch?v=QPQy7jUpmyA&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=18)
19. [Five Steps to Create a New AI Model](https://www.youtube.com/watch?v=jcgaNrC4ElU&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=19)
20. [Open Source in Action with watsonx](https://www.youtube.com/watch?v=Cgiqx0pJuLo&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=20)
21. [How to Add AI to Your Apps Faster with Embedded AI](https://www.youtube.com/watch?v=OThahaOga20&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=21)
22. [How Large Language Models Work](https://www.youtube.com/watch?v=5sLYAQS9sWQ&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=22)
23. [Training AI Models with Federated Learning](https://www.youtube.com/watch?v=zqv1eELa7fs&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=23)
24. [What is Back Propagation](https://www.youtube.com/watch?v=S5AGN9XfPK4&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=24)
25. [Large Language Models Are Zero Shot Reasoners](https://www.youtube.com/watch?v=T-w_5T-j-dA&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=25)
26. [What is MLOps?](https://www.youtube.com/watch?v=OejCJL2EC3k&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=26)
27. [What is Time Series Analysis?](https://www.youtube.com/watch?v=GE3JOFwTWVM&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=27)
28. [Gradient Descent Explained](https://www.youtube.com/watch?v=i62czvwDlsw&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=28)
29. [Supervised vs. Unsupervised Learning](https://www.youtube.com/watch?v=W01tIRP_Rqs&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=29)
30. [What is Monte Carlo Simulation?](https://www.youtube.com/watch?v=7TqhmX92P6U&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=30)
31. [Overfitting, Underfitting, and Bad Data Are Ruining Your Predictive Models](https://www.youtube.com/watch?v=0RT2Q0qwXSA&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=31)
32. [NLP vs NLU vs NLG](https://www.youtube.com/watch?v=1I6bQ12VxV0&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=32)
33. [What are Autoencoders?](https://www.youtube.com/watch?v=qiUEgSCyY5o&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=33)
34. [What are Transformers (Machine Learning Model)?](https://www.youtube.com/watch?v=ZXiruGOCn9s&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=34)
35. [What is an RBM (Restricted Boltzmann Machine)?](https://www.youtube.com/watch?v=L3ynnRgpZwg&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=35)
36. [What is a Knowledge Graph?](https://www.youtube.com/watch?v=y7sXDpffzQQ&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=36)
37. [What is Random Forest?](https://www.youtube.com/watch?v=gkXX4h3qYm4&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=37)
38. [Fluid vs. Crystallized Intelligence](https://www.youtube.com/watch?v=T7Wr7wVK5Wo&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=38)
39. [Edge AI vs. Distributed AI](https://www.youtube.com/watch?v=jevuDDjFEsM&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=39)
40. [What is LSTM (Long Short Term Memory)?](https://www.youtube.com/watch?v=b61DPVFX03I&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=40)
41. [What are GANs (Generative Adversarial Networks)?](https://www.youtube.com/watch?v=TpMIssRdhco&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=41)
42. [What are Convolutional Neural Networks (CNNs)?](https://www.youtube.com/watch?v=QzY57FaENXg&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=42)
43. [What is NLP (Natural Language Processing)?](https://www.youtube.com/watch?v=fLvJ8VdHLA0&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=43)
44. [Use AI-Powered Automation to Accelerate Auto Claims Processing](https://www.youtube.com/watch?v=6dyrBRcC5KA&list=PLOspHqNVtKAC-FUNMq8qjYVw6_semZHw0&index=44)

</details>

## Riferimenti aggiornati

Le pagine correnti di *Machine Learning Systems* sostituiscono gli indirizzi precedenti dei capitoli su introduzione, hardware e sistemi distribuiti. Per ROS 2 Jazzy i collegamenti aprono la documentazione impaginata. I materiali per AIGP sono raggiungibili dal catalogo IAPP collegato nella sezione governance e dal [catalogo degli esami](./CERTIFICAZIONI.md). Il laboratorio UCI punta alla scheda originale del dataset.
