# Knowledge và RAG Architecture

## Pipeline

```mermaid
flowchart LR
  SRC[Alfresco / SharePoint / File / Email] --> ING[Ingestion]
  ING --> PARSE[Docling / Parser]
  PARSE --> META[Metadata & ACL]
  META --> CHUNK[Chunking]
  CHUNK --> EMB[Embedding]
  EMB --> VEC[(Vector Store)]
  META --> IDX[(OpenSearch)]
  Q[User Query] --> POL[ACL Filter]
  POL --> RET[Hybrid Retrieval]
  VEC --> RET
  IDX --> RET
  RET --> RERANK[Reranker]
  RERANK --> LLM[LLM]
  LLM --> ANS[Answer with citations]
```

## Bắt buộc

- ACL theo tài liệu và chunk.
- Đồng bộ xóa/sửa.
- Citation.
- Version document.
- Data lineage.
- Không đưa tài liệu hết hạn vào câu trả lời nếu policy cấm.
- Evaluation định kỳ.

## Multi-tenant

- Index riêng hoặc namespace riêng.
- Encryption key riêng khi cần.
- Không dùng chung embedding cache giữa tenant nếu chứa dữ liệu nhạy cảm.
