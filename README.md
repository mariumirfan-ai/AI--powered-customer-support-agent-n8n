# AI Customer Support Email Agent (n8n + RAG)

An n8n workflow that reads incoming emails, picks out the customer support ones, finds the answer in the company's own documents, and replies in the same email thread.

> Demo project, built and tested with sample data.

![Workflow][Customer support workflow.png]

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

## Run it yourself

1. Import `workflow.json` into n8n.
2. Add your own credentials for Gmail, OpenRouter, Pinecone and Google Gemini.
3. Load your support documents into a Pinecone index, using the same Gemini embedding model as the workflow.
4. Create a Gmail label and select it in the *Customer Support label* node.
5. Send a test email and check the reply before publishing the workflow.

## Author

**Marium Irfan**, AI Automation Specialist
[LinkedIn](https://www.linkedin.com/in/marium-irfan) | [GitHub](https://github.com/mariumirfan-ai)
