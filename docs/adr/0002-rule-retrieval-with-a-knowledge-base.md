# 0002. Retrieve rules from a Bedrock knowledge base on S3 Vectors

Status: Proposed
Date: 2026-11-29

## Context

The review model must see the rules a piece of code may break. The first corpus is the Power of 10 rules and the JPL Institutional Coding Standard for C, a few dozen rules in all. Later releases add question answering over the same rules and user-supplied documents, which make the corpus larger and different per user.

Retrieval quality depends on what is embedded and what is searched for. Embedding C source and matching it against rule prose works poorly; matching short descriptions of code behavior against rule text works better. Fixed-size chunking would split rules across passages and blur citations.

Resources that bill while idle need an ADR (`aws.md`).

## Decision

- Rules are retrieved, not placed in the prompt in full.
- A Bedrock knowledge base with an Amazon S3 Vectors index holds the rules. Embeddings use Amazon Titan Text Embeddings V2 at 1,024 dimensions.
- Each rule is one source file and the data source uses no chunking, so every passage is exactly one rule. Each file has a metadata file with `rule_id`, `document_id`, `level`, `section`, and `page`.
- Passages include an "applies to" line of constructs written for this project, to improve recall for code-derived queries.
- For each review, a small model writes up to eight short descriptions of the code's rule-relevant constructs. Each description retrieves the top five rules; the union is capped at 20 rules.
- The index keeps `AMAZON_BEDROCK_TEXT` and `AMAZON_BEDROCK_METADATA` as non-filterable metadata, as S3 Vectors requires for text this size. Custom metadata stays under the knowledge base's per-vector limits.
- The knowledge base, data source, vector bucket, and index use L1 resources wrapped in a `RuleKnowledgeBase` construct, because `aws-cdk-lib` has no L2 constructs for them.
- Retrieval recall on the labeled evaluation set is the primary quality measure.

## Alternatives

| Alternative | Why not |
|---|---|
| All rules in the prompt | Fits today's corpus, but does not carry over to user-supplied documents, and was not chosen for this project. |
| OpenSearch Serverless | Minimum capacity bills while idle. |
| Aurora PostgreSQL with pgvector | Idle cost or resume delay, and more than the corpus needs. |
| Bedrock Managed Knowledge Base | Simpler, but per-GB and per-retrieval pricing and control over passage boundaries are not yet confirmed. Worth revisiting. |
| Embedding the submitted code directly | Code and rule prose embed poorly against each other. |

## Consequences

- S3 Vectors bills for storage and queries only; idle cost is near zero.
- Search is semantic only: with the text field non-filterable, hybrid keyword search is not available on this store.
- A rule that is not retrieved cannot be reported. Recall must be measured, and query planning and the "applies to" lines tuned against it.
- Query planning adds one small model call per review.
- Changing the embedding model or dimensions replaces the index and requires re-ingestion, which is cheap at this corpus size.
