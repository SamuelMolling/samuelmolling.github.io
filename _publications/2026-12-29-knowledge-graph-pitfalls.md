---
title: "Internal knowledge bases and knowledge graphs: pitfalls and practices"
collection: publications
permalink: /publications/knowledge-graph-pitfalls
excerpt: 'People and agents ask an internal knowledge base for owners, decisions, and the documents behind them. This article covers the pitfalls that make those answers wrong or leaky, and the practices that keep a small graph honest: a rigid ontology, entity resolution, provenance, time, access control on derived data, and evaluation that the builder did not write.'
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

An internal knowledge base stores documents from several systems and returns the passages that answer a question. A knowledge graph adds the things those documents talk about, and the relations between them: which team owns a service, which decision a person wrote, which service depends on another.

I built a small POC to see how far one relational database can go for that job, and where the usual shortcuts fail. The corpus is small. The access lists are example data. The numbers below are from that POC, and they are evidence for the pitfalls, not a product benchmark.

The short version of what I would carry into a company system:

- Score the system on questions the builder did not write, and on whether every required document came back.
- Search with keywords and vectors together, then rerank. A vector index alone misses identifiers and paraphrases in different ways.
- Enforce access on chunks and on every derived row: entities, aliases, edges, summaries, and caches.
- Keep the ontology small and typed. Resolve aliases against a catalog. Put a source and a validity interval on facts that change.
- Stay on tables until the questions need multi-hop walks, corpus-wide summaries, or facts that change often.

## Knowledge base, knowledge graph, and when each one is enough

A knowledge base answers "which passage says this?" The unit of retrieval is a chunk of a document, with a link back to the source.

A knowledge graph answers "which things are connected, and how?" The unit is an entity and an edge. "Who owns invoice-service?" is a graph question if the owner lives in a catalog page and the old name lives in a glossary. "What are the main themes in this design repo?" is a different graph question: it needs a view of the whole corpus, not one passage.

I use a graph when the question cannot be answered from one chunk, or when the same thing appears under several names. I do not start with a graph because the documents mention people and services. Mentions are not relations. A relation needs a type, a source, and a rule for who may see it.

Most internal questions I see are still passage questions. Hybrid search over chunks covers them. The graph earns its cost on the questions that cross documents, and on the questions that use a nickname the document never prints.

## The POC behind the examples

The POC keeps documents, chunks, a lexical index, a vector index, and a small ontology in one Postgres database. Lexical ranking uses `ts_rank_cd`, which scores term density. It is not BM25. Embeddings come from a local model with a 512-token cap. 35 of 1,398 chunks are longer than that cap, so part of those chunks never enters the vector.

The corpus is 214 documents: the public README and 55 ADRs from [nats-io/nats-architecture-and-design](https://github.com/nats-io/nats-architecture-and-design), 140 issues from the same repository, and 18 synthetic documents for a fictional company. Every ACL is example data. Public documents are marked public, except eight marked restricted only to test leakage. The synthetic documents use example groups. No private drive content was read.

Search resolves aliases in the question, expands one hop along edges, runs lexical and vector retrieval, adds a graph list of chunks tied to those entities, fuses the lists with reciprocal rank fusion, and reranks the first 30 chunks with a local cross-encoder. The POC returns passages. It does not generate an answer.

A hit means at least one gold document appears in the top five chunks. That definition is generous for questions that need two or three documents. I report the stricter count separately.

Limits that apply to every number in this article: the corpus is small and in English, the ACLs are examples, lexical ranking is `ts_rank_cd`, and the embedding model truncates at 512 tokens. Graph expansion was added after a failure on the builder-written set, so that set is not held out.

## Pitfalls

Each pitfall below has a symptom, a cause, and the practice that prevents it. The measurements are from the POC.

### Evaluating on the questions you wrote

**Symptom.** The demo scores above 95 percent. The first real users ask differently, and the same system misses.

**Why it happens.** The person who built retrieval writes questions in the vocabulary of the index, and then tunes against those questions. The builder-written set in the POC was 54 question-and-user pairs. Top-5 hit rate was 96.3 percent. Without the reranker it was 85.2 percent. Without the graph list it was 92.6 percent. Without both it was 81.5 percent.

A blind set of 23 scored questions, written without the code, the ranking, or the first question list, scored 82.6 percent with the reranker and 56.5 percent without it. Direct questions were 8/8. Alias questions were 3/7. Cross-entity questions were 8/8 if any gold document counted, and 2/8 if every gold document had to land in the top five.

A second blind set of 30 questions scored 29/30. Its alias questions were easier: 9/10 already hit. Who wrote the set matters. How hard the set is matters just as much. After a blind set is used to tune the system, it is no longer blind.

**Practice.** Collect questions from people who will use the system, with the documents that answer them. Split direct, alias, and multi-document questions. For multi-document questions, score complete recall, not "at least one." Keep one set untouched until a change is ready to measure. Re-run leakage checks on the same change.

### Vector-only search

**Symptom.** A question that names an ADR, an error code, or a service id returns nearby prose and misses the page that contains the token. A question that describes a symptom without the document's words also misses.

**Why it happens.** Embeddings are good at paraphrase and weak at rare identifiers. Keyword search is the reverse. In the POC, alias questions on the first blind set were the weak category: 3/7. Two of those misses were recall failures. The gold document was not in the candidate list at all: one was absent from the top 74 results, the other from the top 77. Paraphrase does not always land near the right vector, and a registered alias only helps when the question uses that alias.

**Practice.** Run lexical and vector retrieval, fuse the ranks, and keep identifiers in the lexical index. Treat alias resolution as a separate step from embedding similarity. Measure recall of the candidate pool, not only the top five. A document that never entered the pool cannot be reranked into the answer.

### No reranker

**Symptom.** The right document is in the candidate list and still sits at rank 6 or 7. Generic pages, such as a repository README, fill the top five.

**Why it happens.** First-stage scores compare a query representation with a document representation. They do not read the pair together. On the builder-written set, removing the reranker dropped the hit rate from 96.3 percent to 85.2 percent. On the first blind set the drop was from 82.6 percent to 56.5 percent. On that blind set, one alias question had the gold ADR at rank 1 after fusion and at rank 7 after the reranker, so the reranker can also demote a correct hit. It still moved the set average by a wide margin. The cost in the POC was latency: on the builder-written set, mean latency went from 54 ms without the reranker to 523 ms with it, after graph access control was in place.

**Practice.** Rerank a short head of the fused list. Log cases where the gold document was in the pool and outside the top five. Those are ranking failures. Cases where it was absent from the pool are recall failures, and a reranker will not fix them.

Widening the pool is not the same fix. In a later lab, raising candidates from 40 to 160 brought missing gold documents into the pool. On the first blind set, the two earlier recall misses then sat at ranks 123 and 173. The reranker only saw the first 30, so the top-five score did not recover. The measured lab configuration on the second blind set also kept generated terms in the lexical index. Complete candidate recall rose from 27/30 to 30/30, and the top-five score moved from 29/30 to 28/30.

### Access checks after retrieval, or missing on the graph

**Symptom.** A search result hides a restricted document, and a debug field, an alias lookup, or a one-hop expansion still prints the restricted service name. Or the user gets two results because restricted chunks occupied the top of the list and were removed afterwards.

**Why it happens.** Retrieval ranks first, and a later filter drops what the user cannot read. The restricted rows already influenced the ranking. The other version of the same bug is narrower: documents and chunks have access control, and the ontology tables do not. In the POC, before row-level security on the ontology, entity names were visible to any user, including restricted service names. Chunk search itself returned 0 leaks across 310 returned chunks and 11 adversarial queries. The graph was the hole.

**Practice.** Filter on the index scan, before fusion and before the reranker. Give derived data the same rule. In the POC, an entity is visible only when it is linked to a chunk the caller can read. An alias follows its entity. An edge is visible only when both ends and at least one source chunk are visible. After that change, the ontology leak test passed. Mean latency on the builder-written set moved from 473 ms to 523 ms. The hit rate stayed 52/54.

The application role must not own the tables, must not be a superuser, and must not bypass row-level security. The user id comes from the authenticated session. A missing or unknown user sees public rows only.

```sql
-- An entity is visible only through a chunk the caller can already read.
-- The subquery runs under the chunks policy.
CREATE POLICY entities_acl ON entities FOR SELECT
  USING (EXISTS (
    SELECT 1 FROM chunk_entities ce
    JOIN chunks c ON c.id = ce.chunk_id
    WHERE ce.entity_id = entities.id
  ));

CREATE POLICY edges_acl ON edges FOR SELECT
  USING (
    EXISTS (SELECT 1 FROM entities e WHERE e.id = edges.src_id)
    AND EXISTS (SELECT 1 FROM entities e WHERE e.id = edges.dst_id)
    AND EXISTS (
      SELECT 1 FROM edge_sources es
      WHERE es.src_id = edges.src_id
        AND es.dst_id = edges.dst_id
        AND es.rel = edges.rel
    )
  );
```

One remaining limit in the POC: a caller who can see an entity can see its seeded aliases, even if a specific alias appears only in a chunk that caller cannot read. Generated aliases can carry the ACL of the source document. Seeded aliases still follow the entity. Close that gap before the alias list itself is sensitive.

### Ontology sprawl

**Symptom.** The graph has dozens of entity types and relation names after a week of extraction. The same fact is stored as `owns`, `owned_by`, `owner`, and `responsible_for`. Queries and access rules cannot keep up.

**Why it happens.** An extractor is asked to "find the entities and relations," and it invents a type for every noun phrase. The schema stops being a contract. Downstream jobs cannot tell a service from a nickname of a service.

**Practice.** Write a small ontology before extraction. The POC allowed five entity types: Service, Team, Person, Repo, and Decision. It allowed five relations: `owns`, `member_of`, `decided`, `depends_on`, and `described_in`. A new type is a schema change, reviewed like any other contract. If a mention does not fit, leave it as text on the chunk. Do not add a type to avoid that decision.

Import entities from catalogs the company already maintains: the service catalog, the team directory, the decision log. Extraction then links mentions to those ids. It does not mint a new entity for every spelling.

### Skipped entity resolution

**Symptom.** "Who owns invoice-service?" misses the page that only says `billing-api`. The graph has two nodes for one service. A dependency walk stops at the old name.

**Why it happens.** Documents use the current name, the previous name, an abbreviation, and a nickname. Without a resolution step, each string is a different thing. The POC seeded aliases such as `invoice-service` and `bill-svc` for `billing-api`, and `the ledger` for `ledger-svc`. A chunk links to an entity when the text contains an alias as a whole word.

Generated aliases did not repair the remaining misses. A local 3B model produced 2,020 aliases in about 43 minutes of CPU time. On the second blind set the top-five score moved from 29/30 to 28/30. On the first blind set it stayed 19/23. Some generated aliases were generic words such as `api`, `customer`, and `slack`. A short generic alias is a poor key for resolution. Query rewrite with the same local model added seconds per query and left the first blind set at 19/23. I would leave both off until a sampled alias list beats the catalog on a held-out set.

**Practice.** Resolve names against a curated alias table, with a normalized form and a source. Require whole-word matches for short aliases. Sample generated aliases before they enter retrieval. Prefer the catalog and the glossary over a model that proposes synonyms. Keep resolution inside the access filter: a caller who cannot see the entity must not resolve its alias.

### Facts with no time dimension

**Symptom.** The graph says a team owns a service. The incident review asks who owned it on the day of the outage. The current edge is the only edge, so the answer is today's owner.

**Why it happens.** Ingest upserts the latest catalog row and deletes the previous one. The knowledge base becomes a mirror of the present. Decisions, owners, and dependencies change, and the old fact is still the fact that explains a past document.

**Practice.** Store validity on the edge: `valid_from`, `valid_to`, and the source that opened or closed it. When ownership changes, close the old edge and insert a new one. Do not delete the old edge. Retrieval for "who owns this now" reads edges whose interval contains the query time, defaulting to now. Retrieval for an incident reads the interval that contains the incident time. The POC did not store validity intervals. That is a gap, and it is the first graph feature I would add before using the graph for incident history.

Invalidating is also how you handle a retracted document. The chunks leave the search index. The edges that only those chunks supported get a `valid_to`. The history stays available to a caller who is allowed to see the source.

### No provenance or citations

**Symptom.** The system returns a fluent paragraph. Nobody can open the document, the section, or the edge that justified it. A wrong extraction cannot be traced.

**Why it happens.** Chunks are stored as text without the source URL, author, or update time. Edges are stored as pairs of names. When an answer is challenged, the only record is the model output.

**Practice.** Every document row keeps source, URL, author, source update time, content hash, and ACL. Every chunk keeps the document id, the section heading, and a copy of the ACL. Every edge keeps the chunks that support it. The POC added `edge_sources` for that reason: an ADR edge points at a chunk of that ADR, and a synthetic catalog edge points at the chunks that mention both ends. The search response returns the document key and the heading with each passage. If a later step writes an answer, each claim cites those passages. If the passages do not support the claim, the system says so.

### Chunking that breaks structure

**Symptom.** A table row is split from its header. A decision is separated from the ADR title. Several chunks of the same long page fill the top five, and the second required document never appears.

**Why it happens.** A fixed character window ignores headings, lists, and code fences. The POC splits on Markdown headings and packs paragraphs up to a character budget, keeping the section title on the chunk. The embedding model still counts tokens. A paragraph under the character budget can exceed 512 tokens once the document title and the section title are included. Those 35 chunks are the ones that lose tail text in the vector.

Search also returns chunks, not documents. The top five can be five slices of one ADR.

**Practice.** Split on the document's own structure. Measure chunk size in the tokenizer of the embedding model, including the title you prepend. Keep the heading on the chunk so a hit can be cited. For multi-document questions, cap how many chunks of one document may occupy the result list, or retrieve per entity and then merge. The POC did not cap chunks per document, and several top-five lists repeated the same document. Complete recall on cross-entity questions stayed at 2/8 and 1/12.

### Stale indexes, and no change feed

**Symptom.** An edited page is still searched in its old form. A revoked permission still returns the document. A deleted page still appears, or its entities still expand the query.

**Why it happens.** The index is rebuilt on a nightly job, or only when someone remembers. Permission changes are treated as content changes, or ignored. Deletes never arrive.

**Practice.** Drive ingest from the source: a webhook, a change stream, or a poll that compares content hashes. Hash the title, the body, and the ACL together, so a permission change reindexes even when the text is identical. Skip unchanged documents. On delete, remove chunks and the graph links that depended on them. Measure time from the source change to the search result, and time from an ACL revocation to the document disappearing for that user.

In the POC, an edit became searchable in 1.329 seconds, and an ACL revocation hid the document for the affected user in 0.645 seconds. A second user who still had access continued to see it. A re-ingest with no changes took 0.022 seconds and updated 0 of 214 documents. Those clocks start when ingest runs. They do not include the wait for a webhook or the next sync. The POC reused files already downloaded. A company system needs the feed, and a monitor on feed lag.

### Trusting extraction without sampling

**Symptom.** The graph looks complete. A sample of edges shows the wrong owner, a dependency copied from a hypothetical, or a relation whose only evidence is a heading in a table of contents.

**Why it happens.** Extraction is cheap to run and expensive to read. The pipeline stores every triple the model emitted. Nobody labels a sample, so the error rate is unknown. The same trust problem shows up in generated aliases: volume looks like coverage.

**Practice.** Sample entities, aliases, and edges before they affect retrieval. Record precision on that sample. Keep the extractor's output in a staging table until the sample passes. Prefer deterministic extraction where the source is structured: an ADR id, an author field, a catalog row. The POC built Decision, Person, and Repo nodes with rules, and took services, teams, and seed aliases from a hand-written catalog. Use a model for the unstructured remainder, and keep the source chunk on every accepted edge.

### A graph database before the questions need one

**Symptom.** The team operates a second database, a sync job, and a new access model. The questions in the evaluation set are still "find the passage" and "who owns this service."

**Why it happens.** Graph tools are the visible part of the design. The questions that need them are multi-hop, corpus-wide, or temporal, and those questions were never written down.

**Practice.** Write the questions first. Relational tables are enough while the walks are one or two hops, the ontology is small, and the same database already enforces access on chunks. The POC stored entities, aliases, and edges as tables and expanded one hop in SQL. Turning that graph list off moved the builder-written hit rate from 96.3 percent to 92.6 percent. The harder result was elsewhere: cross-entity questions often returned one gold document and not the others.

I would consider a dedicated graph store when traversals go past a couple of hops, the relation set is large, and those traversals are a frequent query, not an occasional expansion. I would consider a GraphRAG-style pipeline when the question is about the corpus as a whole, such as themes across a design history, and I can pay for community summaries and their refresh. I would consider a LightRAG-style mix of an extracted graph and vector search when questions routinely need several documents and incremental updates matter. I would consider a temporal graph, in the Graphiti style, when facts change and the question names a time. None of those tools was measured in this POC. The decision is about the questions and the operating cost, including access control on every derived summary.

Until those questions show up in the evaluation set, the work that moves the score is hybrid retrieval, reranking, access control, and complete recall on multi-document questions.

## Graph modeling that stays small

### Types first

An ontology is the list of entity types, the list of relation types, and the rules for which types a relation may connect. Keep it rigid.

| Type | Example | Where it comes from |
|---|---|---|
| Service | `billing-api` | Service catalog |
| Team | `Payments Team` | Team directory |
| Person | an ADR author | Source metadata |
| Repo | the design repository | Source metadata |
| Decision | `ADR-6` | The ADR itself |

| Relation | From | To |
|---|---|---|
| `owns` | Team | Service |
| `member_of` | Person | Team |
| `decided` | Person | Decision |
| `depends_on` | Service | Service |
| `described_in` | Decision | Repo |

If a model proposes `ServiceOwner` or `related_to`, reject it. Map the mention onto a type you already have, or leave it unresolved.

### Resolution

Resolution maps a string in a question or a chunk to one entity id. The alias table is the map. Store the raw alias, a normalized alias, the entity id, and the source of the alias. Resolve the question before expansion. Expand with aliases of the resolved entities and of their one-hop neighbors, and only for rows the caller can see.

Whole-word matching matters. A short alias such as `js` or `api` will otherwise match inside unrelated tokens, or match half the corpus.

### Provenance and time on the edge

An edge without a source cannot inherit access, and it cannot be audited. Store the supporting chunk ids. An edge without time cannot answer a historical question. Store the validity interval. The current fact is the edge whose interval contains now.

### Access on derived data

Chunks copy the document ACL so the filter does not join at query time. Entities, aliases, and edges do not get a free pass because they are "just names." A restricted service name is restricted information. The policy is: show the derived row only when the caller can read a source that supports it.

```sql
CREATE OR REPLACE FUNCTION acl_allows(row_acl text[]) RETURNS boolean
LANGUAGE sql STABLE AS $$
  SELECT 'public' = ANY (row_acl)
      OR row_acl && app_groups()
      OR ('user:' || coalesce(current_setting('app.user', true), '')) = ANY (row_acl)
$$;

ALTER TABLE chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE chunks FORCE ROW LEVEL SECURITY;
CREATE POLICY chunks_acl ON chunks FOR SELECT USING (acl_allows(acl));
```

`FORCE ROW LEVEL SECURITY` matters. Without it, the table owner bypasses the policy. The search role is not the owner.

## Retrieval: hybrid search, fusion, and one hop

Lexical search and vector search produce scores on different scales. Reciprocal rank fusion ignores the scores and uses rank. A chunk that places well in more than one list rises. The constant 60 is the usual default. I kept it.

```sql
-- Lexical candidates. Row-level security hides chunks the caller cannot read.
SELECT c.id, c.document_id, c.heading, c.content
FROM chunks c
WHERE c.tsv @@ query_tsquery
ORDER BY ts_rank_cd(c.tsv, query_tsquery) DESC, c.id
LIMIT candidate_limit;

-- Vector candidates. The same policy applies to this scan.
SELECT c.id, c.document_id, c.heading, c.content
FROM chunks c
ORDER BY c.embedding <=> query_embedding
LIMIT candidate_limit;
```

The graph list is a third candidate list. Seed entities come from alias resolution. Neighbors are one hop away. Chunks linked to a seed weigh more than chunks linked only to a neighbor.

```sql
WITH seeds AS (
  SELECT unnest(seed_ids) AS id
),
nbr AS (
  SELECT dst_id AS id FROM edges WHERE src_id IN (SELECT id FROM seeds)
  UNION
  SELECT src_id FROM edges WHERE dst_id IN (SELECT id FROM seeds)
),
scored AS (
  SELECT ce.chunk_id,
         SUM(CASE WHEN ce.entity_id IN (SELECT id FROM seeds) THEN 2 ELSE 1 END) AS w
  FROM chunk_entities ce
  WHERE ce.entity_id IN (SELECT id FROM seeds)
     OR ce.entity_id IN (SELECT id FROM nbr)
  GROUP BY ce.chunk_id
)
SELECT c.id, c.document_id, c.heading, c.content
FROM scored s
JOIN chunks c ON c.id = s.chunk_id
ORDER BY s.w DESC, c.id
LIMIT candidate_limit;
```

Fusion, in the same spirit as the POC, which applied it after the three lists came back:

```sql
-- ranks are 1-based positions inside each candidate list
SELECT chunk_id,
       SUM(1.0 / (60 + rank)) AS rrf
FROM (
  SELECT chunk_id, rank FROM lexical_ranks
  UNION ALL
  SELECT chunk_id, rank FROM vector_ranks
  UNION ALL
  SELECT chunk_id, rank FROM graph_ranks
) lists
GROUP BY chunk_id
ORDER BY rrf DESC;
```

Then the cross-encoder reranks the head of that list. Expansion helps when the question names one entity and the answer sits on a neighbor. It does not, by itself, place every required document in the top five. That showed up in the blind sets: cross-entity questions hit 8/8 and 12/12 on "any gold document," and 2/8 and 1/12 on "every gold document."

On the first blind set, one cross-entity question counted as a hit with gold documents at ranks 2, 8, and 20. A user who reads only the top five sees one of the three sources.

## When the tables are no longer enough

Stay on the relational store while these are true:

- The evaluation questions are answered by passages, aliases, and one-hop neighbors.
- The ontology fits on a page.
- Access control, transactions, and the source documents already live in that store.
- Freshness is a hash-and-upsert problem, not a graph-rebuild problem.

Move a workload to a graph-oriented system when the evaluation set shows a different shape of question:

- **Multi-hop.** "Which services depend on the datastore owned by the team that owns this API?" needs a path, a path filter, and a latency budget. Repeated path queries are the usual reason to add a graph database.
- **Corpus-wide.** "What did this design history decide about retention?" needs a summary over many documents. Community summaries are one approach. They are derived data, so they inherit the strictest ACL of their sources, and they go stale when a source changes.
- **Changing facts.** "Who owned this service during the March incident?" needs validity intervals and a query time. A temporal graph is useful when that question is common. The interval columns can also live on the edge table until the query pattern outgrows it.

Adding the tool before those questions are in the evaluation set creates a second copy of the corpus. The second copy then needs its own freshness, its own access control, and its own leak test.

## Reference architecture

![Sources flow through hashed documents and structured chunks into lexical, vector, and graph indexes. Retrieval filters by access, fuses, reranks, and returns cited passages.](/images/knowledge-graph-pitfalls/architecture.svg)

The same path, in order:

1. Ingest a source document with its URL, author, update time, content hash, and ACL.
2. Split it on headings and copy the ACL onto each chunk.
3. Update the lexical index, the vector index, and the small graph.
4. At query time, hide every chunk, entity, alias, and edge the caller cannot read.
5. Fuse the lexical, vector, and graph lists, rerank the head, and return passages with their document and section.

The same path serves a person and an agent. Both call one search API. The API sets the caller identity, runs the filtered retrieval, and returns passages with document keys and headings. An agent that needs a citation uses those fields. It does not get a wider index than the person.

Ingest is the other half. A source change updates the document hash. Changed documents replace their chunks, embeddings, and entity links. Added or removed documents rebuild the affected part of the ontology. Access changes travel on the same path as text changes.

Cost in the POC stayed small because the models ran locally. Embedding 214 documents took 37.86 seconds. Extrapolated, that is 176.9 seconds of embedding time per 1,000 documents on the machine used for the measurement, and $0 of embedding API spend. The tables and indexes were 9.59 MB for this corpus. Those figures describe this corpus and this machine. They are not a capacity plan.

## Evaluation of graph-backed retrieval

A single hit rate hides the failures that matter for a graph. I would keep this set of measurements on every change:

| Check | What it catches |
|---|---|
| Top-5 hit rate, by question type | Direct, alias, and cross-entity questions fail differently |
| Every gold document in the top 5 | A multi-document question that returned only one source |
| Gold document present in the candidate pool | Recall failure versus ranking failure |
| Ablation: no reranker, no graph list | Which stage moved the score |
| Leak test: restricted names in results, aliases, expansion, and debug | Graph and logs bypassing chunk ACLs |
| Freshness: edit, delete, ACL revoke | Index lag |
| Latency with access control on | The cost of filtering the graph |

Also record who wrote the questions, and whether the system was tuned on them. The POC builder-written set at 96.3 percent and the first blind set at 82.6 percent are the same retriever. The second blind set at 29/30 shows that a blind set can still be easy. Report all three, and do not average them into one number.

For graph changes, add two checks. Sample extracted edges against the source chunks. And confirm that a user who cannot read the source cannot resolve the alias or walk the edge.

## Best practices

- Write the questions before the schema. Include alias questions and questions that need more than one document.
- Keep a blind evaluation set. Retire it once it has been used for tuning.
- Store provenance on documents, chunks, entities, and edges.
- Chunk on structure, and measure length in tokens.
- Search with a lexical index and a vector index. Fuse ranks. Rerank the head of the list.
- Use a small, fixed ontology. Import ids from existing catalogs.
- Resolve aliases from a curated table. Sample anything a model generates.
- Put validity intervals on facts that change. Close an edge when the fact ends.
- Enforce access before ranking, on chunks and on derived graph data.
- Refresh from source changes, including deletes and ACL changes. Alert on lag.
- Return citations. Do not treat an uncited paragraph as an answer.
- Add a graph database, a corpus summarizer, or a temporal graph when the evaluation questions need multi-hop paths, corpus-wide views, or historical facts.
- Give people and agents the same search API and the same access filter.

## What the POC taught

The builder-written score was the high one. The first blind set was the honest one for that retriever: 82.6 percent top-5, alias questions at 3/7, and complete multi-document recall at 2/8. The second blind set scored 29/30 and still returned every gold document in the top five for only 1 of 12 cross-entity questions. Evaluation design decided what I was allowed to conclude.

The reranker was the stage I would not ship without. Removing it cost more than removing the graph list. The graph list was a small gain on the builder-written set, and the multi-document questions still came back incomplete.

Access control on chunks was not enough. Entity names leaked until the ontology tables inherited visibility from readable chunks. The leak test then passed, at a latency cost of about 50 ms on that measurement.

Generated aliases and query rewrite did not earn their cost on these sets. Widening the candidate pool recovered recall and left the missed documents far below the rerank window.

The limits stay attached to those lessons. The corpus is 214 documents, mostly one public design repository plus 18 synthetic pages. The ACLs are examples. Lexical ranking is `ts_rank_cd`. The embedding model truncates at 512 tokens, and 35 chunks exceed that cap. A larger corpus, real group sync, and true BM25 can move the absolute scores. The failure modes are the part I expect to see again: easy questions written by the builder, access checks that stop at the chunk table, aliases that add noise, and multi-document questions scored as if one source were enough.
{% endraw %}
