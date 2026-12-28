# RAG Knowledge Agent in Microsoft Foundry

A no-code lab that builds a knowledge agent in the Microsoft Foundry playground. The agent answers questions from a PDF stored in Azure Blob Storage, indexed by Azure AI Search, and cites its source.

The sample document is a patient guide for "City Care Clinic". All clinic data is fictional.

## Files

| File | Purpose |
| --- | --- |
| [RAG-Knowledge-Agent-Steps.pdf](RAG-Knowledge-Agent-Steps.pdf) | Step-by-step build guide with screenshots, troubleshooting and test prompts |
| [RAG_Knowledge_Agent.pptx](RAG_Knowledge_Agent.pptx) | Slides: use case, architecture, build steps and what to change for production |
| [healthcare.pdf](healthcare.pdf) | Sample source document to upload and index |

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion
        A[Blob Storage<br/>healthcare.pdf] --> B[Indexer and skillset<br/>chunk and embed]
        B --> C[(Azure AI Search index)]
    end
    subgraph Query
        D[User] --> E[Foundry agent<br/>gpt-5.4]
        E -->|knowledge_base_retrieve| F[Foundry IQ<br/>knowledge base]
        F --> C
    end
```

- **Chunking:** 2,000 characters with a 500-character overlap
- **Embeddings:** `text-embedding-ada-002`
- **Chat model:** `gpt-5.4`

## Prerequisites

- An Azure subscription where you can create resources and assign roles
- Access to the [Azure portal](https://portal.azure.com) and the [Foundry portal](https://ai.azure.com)
- Quota for `gpt-5.4` and `text-embedding-ada-002` in your region (the lab used Switzerland North)

## Build steps

The [PDF guide](RAG-Knowledge-Agent-Steps.pdf) covers each step in detail.

**Azure portal and models**

1. Create a resource group.
2. Create an Azure AI Search service (Free tier) with a system-assigned managed identity.
3. Create a storage account and a private container, then upload `healthcare.pdf`.
4. Create a Foundry resource and project.
5. In Foundry, deploy the chat and embedding models.
6. In the search service, run **Import data > Azure Blob Storage > RAG** to build the index.
   - Give the search identity the **Storage Blob Data Reader** and **Cognitive Services OpenAI User** roles.
   - Untick **Enable document-level permissions**, which is on by default. See [Troubleshooting](#troubleshooting).

**Foundry portal**

7. Create a knowledge base and add the search index as its source.
8. Create an agent with a fixed model (`gpt-5.4`, not `model-router`), remove the default Web search tool and attach the knowledge base.
9. Test the agent in a new playground chat.

Recommended agent instructions:

```text
You answer questions only from the knowledge base.
For every question, first call the knowledge_base_retrieve tool.
Answer only from what it returns, and cite the source document.
If it returns nothing relevant, say "I couldn't find this in the knowledge base."
Never answer from general knowledge or ask the user for details
the knowledge base should contain.
```

## Test prompts

Ask each one in a new chat and check the citation.

| Prompt | Expected answer |
| --- | --- |
| What is Dr. Anjali Mehra specialized in? | General Physician |
| How much is a cardiology visit? | INR 1,200 with Dr. Farhan Qureshi |
| Can I book a Saturday appointment? | No, Monday to Friday only |
| Who is the CEO of City Care Clinic? | Not in the knowledge base; the agent must not invent an answer |

## Troubleshooting

If the agent says it couldn't find an answer that is in the PDF, check in this order:

1. **Was `knowledge_base_retrieve` called?** If only `mcp_list_tools` appears, use a fixed model and the stricter instructions above.
2. **Does Search explorer return results?** If it shows none but the index contains documents, set `permissionFilterOption` to `disabled` in the index JSON. When it is enabled, Search returns chunks only to a user identity that can read the source blob, and the agent connects with a key.
3. **Did the indexer succeed?** Its status should be Success, with a document count above 0.
4. **Is this a new chat?** Earlier "couldn't find" replies can influence the next answer.

With the permission filter off, anyone who can query the index can see every chunk. That is fine for this demo data, but not for confidential documents.

## Clean-up

This permanently deletes the resource group and everything in it:

```bash
az group delete -n <resource-group> --yes --no-wait
```
