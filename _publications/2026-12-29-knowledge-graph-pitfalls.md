---
title: "Internal knowledge bases and knowledge graphs: pitfalls and practices"
collection: publications
permalink: /publications/knowledge-graph-pitfalls
excerpt: 'People and agents ask an internal knowledge base who owns a service, who is on call, and what the team decided. This article covers the pitfalls that make those answers wrong or leaky, and the practices that keep a small graph honest.'
date: 2026-12-29
venue: 'Personal website'
tags:
  - knowledge-graph
  - rag
  - postgres
  - search
  - security
---
{% raw %}
## Summary

An internal knowledge base stores documents and returns the passages that answer a question. A knowledge graph adds the things those documents talk about, and how they connect. A team owns a service. A person wrote a decision. One service depends on another.

I built a small POC to see where the usual shortcuts fail. The numbers below come from that POC. They show the pitfalls. They are not a product benchmark.

What I would carry into a company system:

- Test with questions the builder did not write.
- Search with keywords and vectors, then rerank.
- Apply access rules to documents and to the graph.
- Keep entity types small. Resolve nicknames. Record where a fact came from, and when it was true.
- Stay on ordinary tables until the questions need longer walks across the graph.

## Knowledge base or knowledge graph

A knowledge base answers "which passage says this?" The unit is a chunk of a document, with a link back to the source.

A knowledge graph answers "which things are connected?" The unit is an entity and a relation. "Who owns `billing-api` now?" is a graph question when the owner is on a team page and the old name, `invoice-service`, is in a glossary. "Which services depend on the payments queue, and who is on call?" needs more than one document. "What did we decide about retries, and why?" needs the decision and the reason, which often live on different pages.

I add a graph when one passage cannot answer the question, or when the same thing has several names. A mention is not yet a relation. A relation needs a type, a source, and a rule for who may see it. Most internal questions are still passage questions. The graph pays off when the question crosses documents, or uses a nickname the page never prints.

## The POC

The POC keeps documents, chunks, keyword search, vector search, and a small graph in one Postgres database. Search finds the services named in the question, follows one relation, merges the result lists, and reranks the top of the list. It returns passages with their source. It does not write an answer.

The corpus is a public open-source design-docs repository plus some synthetic company docs, with example permissions.

A hit means at least one expected document appears in the top five passages. That rule is too kind for a question that needs two or three documents. I count those separately.

## Pitfalls

Each pitfall has three parts: what you see, why it happens, and what to do.

### Testing on the questions you wrote

The demo looks excellent. The first real users ask in other words, and the same system misses. The builder writes questions in the words the index already knows, then tunes against those questions. In the POC, questions written by the builder scored about 96 percent. A blind set, written without the code or the first question list, scored about 83 percent. Collect questions from the people who will use the system, with the documents that answer them. For a question that needs several documents, score whether every document came back. Once you tune on a blind set, write a new one.

### Vector search alone

A question that names `billing-api`, an error code, or a queue returns nearby prose and misses the page with that exact name. A question that describes a symptom, without the words on the page, also misses. Embeddings are good at paraphrase and weak at rare names. Keyword search is the reverse. Run both, and merge the ranks. Resolve nicknames as their own step. A document that never entered the candidate list cannot be reranked into the answer.

### No reranker

The right runbook is in the candidate list and still sits just outside the top five. A generic overview page fills the list. The first search scores the question and the passage separately. A reranker reads them together, so the order is usually better. Without the reranker, the blind score in the POC fell to about 57 percent. Rerank a short head of the merged list. If the right document was in the list and still missed the top five, that is a ranking problem. If it was never in the list, a reranker cannot help.

### Access checks that stop at the document

Search hides a restricted runbook, and an alias lookup or a one-hop walk still prints the restricted service name. Or the user gets almost no results, because restricted passages filled the top of the list and were removed afterwards. Ranking first, then filtering, lets hidden rows change the order. The narrower bug is access control on chunks, and none on the graph. In the POC, chunk search had 0 leaks. Entity names still leaked until the graph tables got row-level security. Filter before ranking. Show an entity, an alias, or a relation only when the caller can read a source that supports it. An unknown user sees public rows only.

```sql
-- An entity is visible only through a chunk the caller can already read.
CREATE POLICY entities_acl ON entities FOR SELECT
  USING (EXISTS (
    SELECT 1 FROM chunk_entities ce
    JOIN chunks c ON c.id = ce.chunk_id
    WHERE ce.entity_id = entities.id
  ));
```

### A loose graph, and skipped nicknames

After a week of extraction the graph has dozens of types. The same fact is stored as `owns`, `owner`, and `responsible_for`. "Who owns `invoice-service`?" misses the page that only says `billing-api`. An extractor invents a type for every noun, and each spelling becomes a different thing. Write a small list of types and relations before extraction. Import services, teams, and people from catalogs the company already keeps. Resolve names against a curated alias table. In the POC, generated aliases did not help. Some of them were generic words such as `api` and `customer`. Sample any alias a model proposes before it enters search. A caller who cannot see the entity must not resolve its alias.

### Facts with no date

The graph says the Payments Team owns `billing-api`. The incident review asks who owned it on the day of the outage. The current owner is the only owner on record, so the answer is today's team. Ingest keeps the latest catalog row and drops the previous one. Store a start and an end on the relation. When ownership changes, close the old relation and add a new one. "Who owns this now?" reads the relation that is open today. An incident question reads the relation that was open on that date. The POC did not store these dates. I would add them before using the graph for incident history.

### No source and no citation

The system returns a fluent paragraph. Nobody can open the runbook, the section, or the relation that justified it. Chunks were stored as text, and relations were stored as pairs of names. Keep the URL, author, update time, and permission list on every document. Keep the section title on every chunk. Keep the source passage on every relation. Return those fields with each hit. If a later step writes an answer, each claim should cite a passage. If the passages do not support the claim, the system should say so.

### Chunks that break the page

A table row is split from its header. A decision is separated from the title of the design doc. Several chunks of one long page fill the top five, and the second document the question needs never appears. A fixed character window ignores headings, lists, and code blocks. Split on the document's own structure, and keep the heading on the chunk. Measure length in the embedding model's tokens, including any title you prepend. For questions that need several documents, limit how many chunks of one document can fill the result list.

### Stale indexes, and extraction nobody checked

An edited runbook is still searched in its old form. A revoked permission still returns the page. The graph also shows the wrong owner, because every extracted relation was stored and nobody read a sample. A nightly rebuild misses deletes and permission changes. Extraction is cheap to run and slow to check. Refresh from the source when a document is edited, deleted, or re-permissioned. Hash the text and the permission list together, so a permission change is treated as a change. Sample entities, aliases, and relations before they affect search. Prefer a catalog row or an author field over a model guess. Keep the source passage on every relation you accept.

## Graph modeling that stays small

Use a fictional company with services, teams, people, runbooks, incidents, and design docs. The ontology is the list of types, the list of relations, and which types a relation may connect.

| Type | Example | Where it comes from |
|---|---|---|
| Service | `billing-api` | Service catalog |
| Team | Payments Team | Team directory |
| Person | the on-call engineer | Team directory |
| Document | a runbook or a design doc | The source itself |
| Decision | the retry decision | The design doc |
| Incident | the March outage | The incident review |

| Relation | From | To |
|---|---|---|
| `owns` | Payments Team | `billing-api` |
| `member_of` | a person | Payments Team |
| `on_call` | a person | `billing-api` |
| `depends_on` | checkout | the payments queue |
| `decided` | a person | the retry decision |
| `described_in` | the retry decision | the design doc |

If a model proposes `related_to`, reject it. Map the mention onto a type you already have, or leave it as text.

Aliases map a string to one entity. `invoice-service` and `billing-api` are the same service. Store the alias, the entity, and where the alias came from. Match whole words. A short alias such as `api` otherwise matches half the corpus. Resolve the question before you walk the graph, and only across rows the caller can see.

A relation without a source cannot inherit access, and it cannot be checked. Store the passage that supports it. A relation without dates cannot answer "who owned `billing-api` during the March incident?" Store when the fact started and when it ended. The current fact is the one whose dates include today. When the fact ends, close the relation. Do not delete it.

Chunks copy the document permission list, so the filter does not need a join. A restricted service name is restricted information. Show the entity, the alias, or the relation only when the caller can read a source that supports it. The search role must not own the tables, and it must not bypass row-level security.

Search itself stays simple. Keyword search catches names such as `billing-api`. Vector search catches a paraphrase, such as "the old invoicing service." A third list comes from the graph: passages tied to the named service, and to its neighbors one step away. Merge the three lists by rank, then rerank the top of the result. In the POC, questions that needed several documents rarely returned all of them: about 2 in 8 on one blind set, and about 1 in 12 on the other. Finding one useful page is not the same as finding every page the answer needs.

## When tables stop being enough

Stay on the relational database while the questions are answered by passages, nicknames, and one step across the graph. The ontology fits on a page, and the same database already enforces access. Move a workload when the evaluation questions change shape. A path such as "which services depend on the queue owned by the team that owns this API?" is a reason to look at a graph database. A question about themes across many design docs is a reason to look at a corpus summary, in the style of GraphRAG or LightRAG. "Who owned this service during the March incident?" needs dates on the facts, in the style of a temporal graph such as Graphiti. None of those tools was measured in this POC. Add one only when the questions need it. The second copy of the data still needs freshness, access control, and a leak test.

## Reference architecture

![Sources flow through hashed documents and structured chunks into lexical, vector, and graph indexes. Retrieval filters by access, fuses, reranks, and returns cited passages.](/images/knowledge-graph-pitfalls/architecture.svg)

A person and an agent use the same search API. The API hides what the caller cannot read, and returns passages with the document and the section. A source change updates the document, its chunks, and its links in the graph. A permission change travels on the same path as a text change.

## Best practices

- Write the questions before the schema. Include nicknames, and questions that need more than one document.
- Keep a blind evaluation set. Replace it after you tune on it.
- Store the source on documents, chunks, and relations.
- Split documents on headings, and measure chunk length in tokens.
- Search with keywords and vectors. Merge the ranks. Rerank the top of the list.
- Keep a small, fixed set of entity types. Import ids from existing catalogs.
- Resolve aliases from a curated table. Sample anything a model generates.
- Put dates on facts that change. Close a relation when the fact ends.
- Enforce access before ranking, on passages and on the graph.
- Refresh when a source document is edited, deleted, or re-permissioned.
- Return citations with every answer.
- Add a graph database or a corpus summary only when the questions need longer paths or a view of the whole collection.
- Give people and agents the same search API and the same access filter.

## What the POC taught

- Questions written by the builder scored about 96 percent. A blind set scored about 83 percent. Without the reranker, that blind score fell to about 57 percent.
- Chunk search had 0 leaks. Entity names still leaked until the graph tables got row-level security.
- Generated aliases did not help. A curated alias list is the safer start.
- Questions that needed several documents rarely returned all of them: about 2 in 8, and about 1 in 12, on the two blind sets.

The limits are part of those lessons. The corpus is small, the permissions are examples, keyword ranking is not true BM25, and the embedding model cuts text off at 512 tokens. A larger corpus and real group sync can move the scores. The failures I expect to see again are easy questions written by the builder, access checks that stop at the document, noisy aliases, and multi-document questions scored as if one source were enough.
{% endraw %}
