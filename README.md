# AI Customer Support Email Agent (n8n + RAG)

An n8n workflow that reads incoming emails, picks out the customer support ones, finds the answer in the company's own documents, and replies in the same email thread.

> Demo project, built and tested with sample data.

![Workflow](CutomerSupportWorkflow.png)

## The problem

Support inboxes fill up with the same questions. Someone has to separate real support emails from everything else, look up the answer, and write a reply. Customers wait while that happens.

## How it works

```mermaid
flowchart LR
    A[Gmail Trigger] --> B[Text Classifier]
    B -->|Customer support| C[AI Agent]
    B -->|Others| D[No action]
    E[(Pinecone knowledge base)] --> C
    C --> F[Add Gmail label]
    F --> G[Reply in thread]
```

1. **Gmail Trigger** picks up each new email.
2. **Text Classifier** sorts it into *Customer support* or *Others*. Other emails are left untouched.
3. **AI Agent** searches the Pinecone knowledge base and writes an answer from what it finds.
4. **Gmail** labels the email, so the team can see what was handled, and sends the reply in the same thread.

## Tools

| Tool | Used for |
|---|---|
| n8n | Workflow and logic |
| Gmail | Trigger, labels and replies |
| OpenRouter | Chat models for the classifier and the agent |
| Pinecone | Vector database holding the support documents |
| Google Gemini | Embeddings for document search |

## Design decisions

- **Classify first.** The agent only runs on support emails, which avoids unwanted replies and saves model costs.
- **Answers come from documents.** The agent searches the company's own content through RAG instead of relying on the model's general knowledge.
- **Every handled email is labelled.** The team can review what the agent replied to at any time.

## How it is set up

1. Support documents are loaded into a Pinecone index using Gemini embeddings.
2. Gmail, OpenRouter, Pinecone and Google Gemini are connected through n8n credentials.
3. The agent uses the same embedding model to search the index, so questions match the right documents.
4. A dedicated Gmail label marks every email the agent has handled.

The workflow file is not included in this repository. I'm happy to give a live walkthrough on request.

## Author

**Marium Irfan**, AI Automation Specialist
[LinkedIn](https://www.linkedin.com/in/marium-irfan) | [GitHub](https://github.com/mariumirfan-ai)
