# corrective-rag

This repository showcases the Corrective RAG - advanced information retrieval and response generation system. It extends the standard RAG approach by dynamically evaluating and correcting the retrieval process, combining the power of vector databases, web search, and language models to provide accurate and context-aware responses to user queries.

To start working with this repo, do the following

1. Restore uv project

```bash
uv sync
```

2. Create .env file in the root directory and set `OPENAI_API_KEY` and `OPENAI_API_BASE` (**if using AzureOpenAI**)

3. Open [main.ipynb](./main.ipynb) Jupyter notebook and follow along.

## Resources

- Corrective Retrieval Augmented Generation - https://arxiv.org/abs/2401.15884
