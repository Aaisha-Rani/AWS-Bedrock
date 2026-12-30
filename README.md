# Chat with PDF: a RAG app on Amazon Bedrock

Ask questions about your own PDF files. The app finds the most relevant parts of the documents and uses a large language model on Amazon Bedrock to write the answer (Retrieval-Augmented Generation).

## How it works

```mermaid
flowchart LR
    A[PDF files in data/] --> B[Split into chunks]
    B --> C[Titan embeddings]
    C --> D[(FAISS index)]
    Q[Your question] --> E[Find top 3 chunks]
    D --> E
    E --> F[LLM on Bedrock]
    F --> G[Answer]
```

1. **Load and split:** PDFs are read from the `data` folder and split into chunks of 10,000 characters with a 1,000 character overlap.
2. **Embed and store:** each chunk becomes a vector with Amazon Titan Embeddings and is saved in a local FAISS index.
3. **Retrieve:** the 3 chunks closest to the question are selected by similarity search.
4. **Answer:** the chunks and the question go to the model you choose. The prompt tells the model to say it doesn't know rather than make up an answer.

## Tech stack

Python, Amazon Bedrock, LangChain, FAISS, Streamlit

| Purpose | Model | Bedrock model ID |
|---|---|---|
| Embeddings | Amazon Titan Embeddings G1 - Text | `amazon.titan-embed-text-v1` |
| Answers | AI21 Jurassic-2 Mid | `ai21.j2-mid-v1` |
| Answers | Meta Llama 2 Chat 70B | `meta.llama2-70b-chat-v1` |

> This project was built in June 2024 with the models available then. Bedrock retires older models over time, so if a request fails, check the [Bedrock model lifecycle page](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html) and change the `model_id` values (and their `model_kwargs`) in `app.py`.

## Run it

You need Python and an AWS account with access to the Bedrock models.

```bash
git clone https://github.com/Aaisha-Rani/AWS-Bedrock.git
cd AWS-Bedrock
pip install -r requirements.txt
aws configure        # enter your keys and a region where the models are available
mkdir data           # put your PDF files in this folder
streamlit run app.py
```

In the app, click **Vectors Update** to index the PDFs, type a question, then choose a model. Bedrock requests are billed to your AWS account.

## Files

| File | What it does |
|---|---|
| `app.py` | The RAG app |
| `claude.py` | Small test script that calls AI21 Jurassic-2 (the file name is historical) |
| `llama2.py` | Small test script that calls Llama 2 |
| `stablediffusion.py` | Small test script that generates an image with Stable Diffusion XL |

## Limitations

- Three 10,000 character chunks can be longer than Llama 2's input limit. Use a smaller `chunk_size` for long PDFs.
- Scanned PDFs without a text layer are not supported.
