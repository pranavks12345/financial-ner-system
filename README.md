# Financial News Knowledge Graph

**Ask questions about markets in plain English.** This system reads financial news, extracts companies, people, and events with a fine-tuned FinBERT model, stores the relationships in a Neo4j knowledge graph, and answers questions by translating them into Cypher queries.

Built from Finnhub news coverage of AAPL, MSFT, NVDA, GOOGL, AMZN, and TSLA.

## What it does

- **Entity extraction.** A fine-tuned FinBERT token-classification model finds financial entities, backed by gazetteers and an LLM validation step.
- **Event and relationship extraction.** Connects entities to the events they appear in, such as earnings reports or partnerships.
- **Knowledge graph.** Loads entities, relationships, and events into Neo4j with uniqueness constraints and indexes.
- **Natural-language querying.** A Flask web interface uses spaCy to detect query intent, fills Cypher templates, and returns results with confidence scores.

## Pipeline

| Stage | Files | Role |
|---|---|---|
| Collect | `test_api.py` | Pulls news from the Finnhub API |
| Clean | `preprocessing_kg.py`, `post_cleaning_normalization.py` | Cleans and normalizes raw text |
| Fine-tune | `fine_tuning_model.py`, `train_local_ner.py` | Trains the FinBERT NER model |
| Extract | `ner_for_all.py`, `final_ner_processing.py`, `gold_standard_creation.py` | Entity extraction, validation, and gold-standard labels |
| Relate | `event_rel.py`, `counter_post.py`, `event_utils.py` | Relationships and event linking |
| Load | `kg_loader_neo4j.py` | Writes the graph to Neo4j |
| Query | `frontend.py` | Web UI for natural-language questions |

## Setup

```bash
pipenv install
python -m spacy download en_core_web_sm
```

Create a `.env` file (or export these variables):

```bash
NEO4J_URI=neo4j://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password
FINNHUB_API_KEY=your_api_key
OPENAI_API_KEY=your_api_key
```

## Running the query interface

Make sure Neo4j is running and the graph has been loaded, then start the app:

```bash
python frontend.py
```

Open **http://localhost:5000** and try one of the sample questions, or ask your own.

## Example questions

- Compare Apple and Microsoft in terms of partnerships and competitive relationships
- Show me all merger and acquisition events with financial impact
- Which companies have investment relationships and what are the values?
- Find companies that are both competitors and partners in different contexts
- What events involving Tesla have the highest market impact?

## Tech stack

Python, FinBERT (Hugging Face Transformers), spaCy, OpenAI API, Neo4j, Cypher, Flask, Finnhub API.

## Author

Pranav Kumarsubha · [LinkedIn](https://linkedin.com/in/pranav-kumarsubha) · [GitHub](https://github.com/pranavks12345)
