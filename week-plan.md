### Week 1: Orientation — AWS AI Landscape

Goal: Understand the “map” of AWS AI services.
-	Read service overviews: Bedrock, SageMaker, OpenSearch, Neptune, Kendra, Comprehend Medical.
-	In AWS console, open Bedrock playground (try Claude or Llama).
-	Deliverable: One hello world Bedrock app in Python and TypeScript (e.g., “summarize a paragraph”).

⸻

### Week 2: Bedrock + Embeddings

Goal: Get comfortable with LLM + embeddings workflows.
-	Learn how to call Bedrock embeddings API.
-	Store embeddings in a simple format (JSON or DynamoDB).
-	Deliverable: Script that embeds a set of docs and retrieves top-k by cosine similarity.

⸻

### Week 3: Vector Search with OpenSearch

Goal: End-to-end RAG pipeline with vector DB.
-	Deploy OpenSearch Serverless with vector index.
-	Ingest a few documents (S3 → Bedrock → embeddings → OpenSearch).
-	Query pipeline: query → embed → k-NN → return results → call Bedrock LLM.
-	Deliverable: A simple RAG Q&A CLI.

⸻

### Week 4: Kendra for Enterprise Search

Goal: Explore managed connectors + hybrid retrieval.
-	Set up Kendra index with sample docs (S3 PDFs, SharePoint or Confluence if you have access).
-	Use Kendra + Bedrock integration for Q&A.
-	Deliverable: Demo that answers questions over a set of PDFs, showing hybrid search (keyword + vector).

⸻

### Week 5: Knowledge Graphs with Neptune

Goal: Explore GraphRAG patterns.
-	Load a mini FHIR graph: Patients → Encounters → Observations.
-	Query Neptune with Gremlin or openCypher.
-	Combine with Bedrock: graph query → context → LLM summarization.
-	Deliverable: Script that answers a patient-specific query using graph data + LLM.

⸻

### Week 6: Agentic Workflows

Goal: Add orchestration + tool use.
-	Use Step Functions or LangChain.js with Bedrock.
-	Example: multi-step agent:
1.	Query OpenSearch.
2.	If insufficient context, query Neptune.
3.	Summarize with Bedrock.
-	Deliverable: Small RAG+Graph agent pipeline.

⸻

### Week 7: Domain-Specific AI (Healthcare)

Goal: Explore AWS’s healthcare tools.
-	Comprehend Medical → extract conditions, medications, PHI from text.
-	Try combining Comprehend Medical → Bedrock summarization → Neptune storage.
-	Deliverable: Pipeline that ingests a free-text note, extracts structured info, and stores relationships in Neptune.

⸻

### Week 8: Capstone Project

Goal: Tie it all together.
-	Build a FHIR-aware AI assistant prototype:
-	Upload FHIR bundles / clinical docs (S3).
-	Create embeddings (Bedrock) + vector index (OpenSearch).
-	Build a small Neptune graph of entities.
-	Query: “Summarize cardiovascular history for patient X” → hybrid retrieval (vector + graph) → Bedrock answer.
-	Deliverable: A working demo app (CLI or simple web UI).

⸻

### 📂 Suggested Tooling
-	Python: FastAPI, boto3, LangChain.
-	TS/JS: Next.js (UI), AWS SDK v3, LangChain.js.
-	Infra: CDK (TS) or Terraform.
-	Data: Start with synthetic FHIR bundles (e.g., Synthea).
