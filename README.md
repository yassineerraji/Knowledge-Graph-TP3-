# Introduction to Graph Machine Learning (Neo4j + GDS)

This project contains a self‑contained Jupyter notebook (`graph_ml_intro_SOL.ipynb`) that demonstrates predicting stream language in a Twitch‑like network using a graph pipeline in Neo4j and a simple scikit‑learn classifier.

The workflow:
- Load nodes and edges into Neo4j (via `LOAD CSV`).
- Project the graph into the Graph Data Science (GDS) in‑memory graph.
- Compute embeddings (Node2Vec) with GDS.
- Export features to Python and train a classifier (RandomForest) with scikit‑learn.

## Prerequisites
- Docker and Docker Compose
- Python 3.9+ (tested with Python 3.10)

Neo4j is provisioned via `docker-compose.yml` with the required plugins:
- APOC
- Graph Data Science (GDS)
- Bloom

## Quick start

1) Start Neo4j with plugins

```bash
docker compose up -d
```

This exposes:
- Neo4j Browser at http://localhost:7474
- Bolt driver at bolt://localhost:7687

Default credentials from `docker-compose.yml`:
- username: `neo4j`
- password: `password`

2) Install Python dependencies

```bash
pip install -r requirements.txt
```

3) Launch the notebook

```bash
jupyter notebook
```

Open `graph_ml_intro_SOL.ipynb` and run cells top to bottom. The notebook will:
- Connect to Neo4j at `bolt://localhost:7687` using the above credentials
- Create constraints and load data via CSV (see the `LOAD CSV` Cypher queries)
- Project the graph to GDS, compute Node2Vec embeddings, and visualize with matplotlib/seaborn
- Split data and train/evaluate a RandomForestClassifier (scikit‑learn)

If you changed credentials, update the connection cell:
```python
url = "bolt://localhost:7687"
username = "neo4j"
password = "password"
```

## Notes
- The notebook may reference `gds.beta.node2vec.write`. On newer GDS versions, use `gds.node2vec.write`.
- `result.to_df()` requires `pandas` (already included in `requirements.txt`).
- If Bolt connection fails, ensure the container is running and the ports/credentials match the compose file.

## Stopping the stack
```bash
docker compose down
```