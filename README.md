# Data Mining Project

This repository explores patterns in social-media data through graphs. It contains two Python notebooks that turn tweets into networks, then study who has influence and which topics tend to appear together.

## What you will find here

### Influencer and KOL discovery
The first notebook builds a network of Twitter users based on mentions. It measures things like reach, activity, and how often a person connects different parts of the network. The result is a ranking of key opinion leaders (KOLs), or accounts that may be especially important in conversations.

It can also export the network and load a selected subgraph into Neo4j for interactive graph exploration.

### Hashtag communities
The second notebook builds a graph where hashtags are the nodes and shared appearances in tweets are the connections. It looks for groups of closely related hashtags, and compares several ways of finding those groups:

- Community detection
- Random-walk based text embeddings
- Graph neural network embeddings
- Clustering and community quality checks

The goal is to show how people discuss a topic by revealing clusters of related hashtags and the themes they represent.

## Repository structure

```text
.
├── Source Code/
│   ├── PS_1_Data_Mining.ipynb    # Influencer and KOL analysis
│   └── PS_2_Data_Mining.ipynb    # Hashtag community detection
├── Visualisations/
│   └── sample.txt                # Placeholder for charts and images
├── README.md
└── requirements.txt
```

The Visualisations folder is reserved for charts, graphs, screenshots, and other output that may be added later.

## Getting started

The notebooks were designed for Google Colab, but they can also be run locally with Jupyter.

1. Clone this repository.
2. Install the Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Open either notebook from the `Source Code` folder.
4. Add or update the dataset path and, for Neo4j steps, provide your database connection details.

## Outputs

Depending on the notebook and configuration, the project can produce:

- Ranked lists of influential accounts
- Centrality measurements for users
- Nodes and edges for graph databases
- Hashtag communities and representative tags
- Embeddings and clustering comparisons
- Tables and charts that can be saved in `Visualisations`

## Notes

The notebooks expect a tweet dataset in JSON Lines (`.jsonl`) format. The data files are not included in this repository, so update the dataset paths in the notebooks before running them.

The hashtag notebook includes GPU-oriented sections using cuML and cuPy. Those parts require a compatible NVIDIA GPU and RAPIDS environment. The community and CPU-friendly sections can still be used in a regular Python environment.
