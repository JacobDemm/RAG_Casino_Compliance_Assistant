# Casino Compliance Assistant

A retrieval-augmented generation (RAG) assistant for gaming regulation and compliance, with a controlled comparison of three open-source LLMs (Llama 3.1 8B, Mistral 7B, Phi-3 mini) run locally through Ollama.

**Authors:** Jacob Demmons and Pranil Napit
**Course project:** DSCI 6004 final project
**Paper:** see `paper/` (add the PDF or link here)

## What this project does

The system answers compliance questions from 12 public regulatory documents. For each question it retrieves the most relevant sections and asks an LLM to answer using only that text and to cite its sources. We run the same pipeline with three models, with and without retrieval, and evaluate:

- **Retrieval quality:** hit rate at k, MRR, and recall
- **Answer quality:** ROUGE-L, BERTScore, a number-support check, and manual scoring (1-5 correctness plus hallucination flags)
- **Operational cost:** latency per answer

## Repository contents

Adjust this list to match your repository.

```
.
├── README.md
├── DSCI6004_Final_Project.ipynb   # full pipeline, Parts 1-7 (rename if yours differs)
├── corpus/                        # the 12 source PDFs + manifest.csv
├── Results/
│   ├── chunks.csv                 # 690 chunks with document, section, page labels
│   ├── questions.csv              # 14 questions with reference answers
│   ├── retrieval_eval.csv         # hit@k per question
│   ├── generations.csv            # all 84 model outputs
│   ├── scored.csv                 # outputs with automatic metrics
│   ├── manual_scorer_A.csv        # manual scoring sheets
│   ├── manual_scorer_B.csv
│   ├── manual_final.csv           # merged manual scores
│   ├── results_table.csv          # summary table used in the paper
│   └── results_charts.png
├── slides/                        # proposal and final presentation
└── paper/                         # final report
```

## Corpus

Twelve PDFs from five public sources. The URL and download date for each file are in `corpus/manifest.csv`. The two eCFR files were retrieved as current as of 11/12/2026.

| Source | Files | Contents |
|---|---|---|
| Nevada gaming regulations | `Nevada_Operations`, `Nevada_Accounting` | Regulation 5A (interactive gaming), Regulation 6 (accounting) |
| New Jersey Casino Control Act | `NJ_General_Info`, `NJ_Licensing`, `NJ_Internet_Gaming`, `NJ_Operations`, `NJ_Sanctions`, `NJ_Fees_Taxes` | Articles 1, 6, 6C, 7, 9, and 11 |
| New Jersey self-exclusion rules | `NJ_Exclusion` | N.J.A.C. 13:69G |
| FinCEN | `eCFR_Casino_Card_Rules`, `FinCEN_Sus_Activity` | 31 CFR Part 1021 and the 2003 suspicious activity reporting guidance for casinos |
| NIGC | `eCFR_Standards` | 25 CFR Part 542 (minimum internal control standards) |

The 2003 FinCEN guidance cites a CFR number that has since been renumbered. We kept it as written.

## Requirements

- Python 3 (we used Anaconda on Windows)
- [Ollama](https://ollama.com) (the notebook shows version 0.40.16)
- About 16 GB of RAM is recommended for the 7-8B models, and roughly 13 GB of disk space for the three models
- Python packages:

```
pip install pypdf chromadb sentence-transformers ollama psutil pandas rouge-score bert-score matplotlib
```

Add exact package versions here (`pip list` or `pip freeze`) so others can reproduce your environment.

## Models

| Model | Ollama tag |
|---|---|
| Llama 3.1 8B | `llama3.1:8b` |
| Mistral 7B | `mistral:7b` |
| Phi-3 mini | `phi3:mini` |

## How to run

1. **Install Ollama** from https://ollama.com and make sure the app is running (on Windows it appears in the system tray).
2. **Pull the models:**
   ```
   ollama pull llama3.1:8b
   ollama pull mistral:7b
   ollama pull phi3:mini
   ```
3. **Set your paths.** The notebook uses absolute paths such as `C:/Users/<you>/NLP_Casino_Regulation_PDFs/Results/`. Change the `BASE` (and corpus) paths in each part to match your machine.
4. **Add the corpus.** Put the 12 PDFs in `corpus/`. Download them from the sources listed in `corpus/manifest.csv`, or use the copies in this repository.
5. **Run the notebook in order:**

| Part | What it does |
|---|---|
| 1 | Installs packages, checks Ollama, and tests the three models |
| 2 | Loads the PDFs and writes the corpus manifest |
| 3 | Cleans text, chunks by section, builds the question set, and checks it |
| 4 | Builds the Chroma index and evaluates retrieval (hit@k, MRR, recall) |
| 5 | Builds the RAG and no-retrieval pipelines and generates all 84 answers |
| 6 | Computes ROUGE-L, BERTScore, and the number-support and abstention checks, then merges manual scores |
| 7 | Builds the results table and charts |

Generating all answers takes a while on a laptop CPU, so keep the machine awake and close other heavy programs.

## Pipeline details

- **Parsing:** `pypdf`, page by page. Repeated header and footer lines are removed.
- **Chunking:** split at section numbers with regular expressions for each document family, with a 350-word limit, 50-word overlap, and fragments under 20 words dropped. Each chunk keeps its document, section, and page. The FinCEN guidance has no numbered sections, so it is labeled by page.
- **Embeddings:** `BAAI/bge-small-en-v1.5` with normalized vectors and the recommended query prefix.
- **Vector store:** Chroma with cosine distance (690 chunks).
- **Retrieval:** top 5 chunks across all 12 documents, with no document filter.
- **Generation:** the prompt tells the model to answer only from the retrieved context, cite the document and section or page, and reply "Not answered in the provided documents." when the context lacks the answer. The no-retrieval baseline uses a separate prompt with the question only.
- **Decoding:** temperature 0, seed 42, 4,096-token context for all three models.

## Question set

`Results/questions.csv` holds 14 questions: 9 single-fact lookups, 2 cross-jurisdiction comparisons, 1 multi-part question, and 2 unanswerable questions. Each answerable question has a reference answer written only from the corpus and the source document and section where the answer appears. For the unanswerable questions, the correct answer is "Not answered in the provided documents."

## Evaluation

- **Retrieval:** hit@1/3/5, MRR, and recall@5 against the recorded source section.
- **Automatic:** ROUGE-L, BERTScore (`distilbert-base-uncased`), a number-support check (numbers in an answer that appear in none of the question, the reference, or the retrieved text), and a keyword-based abstention check.
- **Manual:** 42 answers scored blind by two annotators (6 scored by both) on a 1-5 correctness scale, plus yes/no flags for unsupported numbers, citations, and claims.
- **Operational:** latency per answer on a CPU laptop.

RAGAS was planned in the proposal but not used. The number-support check and manual hallucination flags took its place.

## Headline results

Full tables and discussion are in the paper.

- A relevant section appeared in the top 3 results for all 12 answerable questions.
- Retrieval roughly doubled ROUGE-L and nearly eliminated numbers not supported by the sources.
- Manual scoring still flagged unsupported content in many retrieval answers, and the three models were close in average correctness.

## Limitations

The study covers 14 questions, two annotators with moderate agreement on some flags, and a single run per configuration on one laptop. Section labels come from pattern matching that we spot-checked. ROUGE-L and BERTScore favor answers that copy the reference wording, and abstention detection is keyword-based. See the paper for the full discussion.

## Notes on reuse

Regulations change. Check the current text of any rule before relying on an answer from this system, since it is a research prototype and not legal advice.

## Acknowledgments

Add your AI-assistance disclosure here if your course requires one.

## License

Add a license (for example MIT) if you want others to reuse the code.
