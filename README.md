# cs-support-agent — SpruceTech Smart Customer Support (Know What You Know)

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Implementation repo for the capstone project of *AI Agents, Illustrated*, Chapter 12: **Agentic RAG customer support**.
It has exactly one highlight — **self-verification of answers**: when the knowledge base has the material, answer with citations to the source; when it does not, never fabricate — fall back to a human handoff.

```
User question → intent classification (classify_intent tool, front-desk triage)
  ├─ kb       → local retrieval of TopK chunks → chunk injection → answer with citations ([n])
  │             → sentence-by-sentence self-verification (citation existence + chunk overlap)
  │             ├─ pass → citations event + evidence panel
  │             ├─ fail → answer again once with the failure reason fed back (C038 loop) → fail again → hand off to human
  │             └─ empty retrieval → honestly say "the knowledge base has nothing" (no fabrication, no automatic handoff)
  ├─ ticket   → create_ticket opens a ticket with an audit trail → human follow-up
  ├─ handoff  → direct handoff to human (session ends; no automatic reply afterwards)
  ├─ chitchat → brief small talk (no KB lookup)
  └─ unknown  → clarify once → still unclear → hand off to human
```

The book's ChromaDB narrative is replaced with **local term-frequency vector retrieval** (pure stdlib, CJK bigrams + cosine, runs with no network; same capability, teaching-oriented framing).
Since v2 the orchestration uses a **LangGraph StateGraph** (aligned with the book's ch12 framework: the five routes, the verify-and-re-answer conditional edge, and the human-handoff wrap-up all live inside the graph).

## Quick Start

```bash
# Backend (no key, no network, all green)
pip install -e ".[dev]"
pytest -q                                    # 110 tests

# Offline demo (LLM_MODE=mock, driven by routing marker words, no keys at all)
python -m cs_support_agent                   # 127.0.0.1:8803

# Frontend
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run dev                                  # 127.0.0.1:5803 (/api proxied → 8803)

# live mode: copy .env.example to .env and fill in the OpenAI-compatible trio (LLM_MODE=live)
```

Demo utterances in mock mode: `How do I return a product?` (answer with citations) · `When is the year-end bonus paid out?` (no retrieval results)
· `Our department's printer is broken; please file a repair ticket for me` (opens a ticket) · `yeah, that thing`×2 (clarify → handoff) · `transfer to a human`.

## Three-Branch Fallback (the book's Chapter 12 guardrails; all genuinely implemented + live smoke-tested)

| Branch | Trigger | Behavior | Live result (MiniMax-M3) |
|---|---|---|---|
| No retrieval results | Top retrieval score < 0.12 | Fixed honest wording + asks about human handoff; no LLM call, no fabrication | "year-end bonus" → honestly told no material available ✓ |
| Unclear intent | unknown, still unclear after one clarification | Fixed wording + automatic human handoff | clarify → re-ask → ended ✓ |
| Verification fails | sentence without citation / citation out of range / chunk overlap < 0.3 | Answer again once with the reason fed back → fail again → human handoff; an answer never ships with defects | real model's paraphrase blocked → fed back for re-answer ✓ |
| Intent = handoff | classify_intent = handoff | No generation round started; wraps up directly | messages after handoff are intercepted ✓ |

**Iron rule on citations**: every [n] in an answer must point to a chunk returned by the current retrieval; every substantive sentence must have
bigram overlap ≥ 0.3 with the cited chunk. Answering "I don't know — transferring to a human" is preferred over fabricating. Sample live-tested answer:

> A product can be returned within 7 days of receipt [1], and must be kept in its original packaging with all accessories included [1].
> As for shipping fees, the buyer bears the return shipping cost for non-quality issues [1].

## Structure

```text
src/cs_support_agent/
├── config.py        # env assembly, fail-fast (LLM_MODE required; live refuses to start missing any of the trio)
├── llm.py           # LLMClient protocol + LiveLLM (<think> stripping / wire passthrough) + FakeLLM test double
├── mock_llm.py      # MockLLM offline demo double (routing marker words)
├── store.py         # SQLite thin DAO (sessions/messages/kb_articles/tickets)
├── kb.py            # ★ Retriever: CJK bigram term-frequency vectors + cosine TopK + hit threshold
├── kb_seed.py       # 16 fictional FAQ entries (after-sales / account / reimbursement / general; salary deliberately not covered = the no-results demo slot)
├── verify.py        # ★ Citation verifier: sentence-level citation existence + chunk overlap; rejects on failure
├── agent/
│   ├── prompts.py   # persona "Shanshan" + citation discipline + chunk injection + fixed fallback wording
│   ├── tools.py     # classify_intent / answer_with_citations / create_ticket / handoff_to_human
│   ├── graph.py     # ★ customer support flow graph: five routes + verify-and-re-answer conditional edge + human handoff in-graph (12-node StateGraph)
│   └── support.py   # wiring layer of the support Agent (SSE queue bypass; the graph runs on a daemon thread)
└── api/routes.py    # REST + SSE (the only consumption surface of the M05 frontend)
frontend/            # React 18 + TS: chat page (citation panel) / knowledge base page / tickets page
```

## Guardrail Checklist

- After a handoff the session is `handed_off`; subsequent messages are intercepted via an error event and never auto-replied;
- Session turn cap is 20 (at the cap, no LLM call — wrap up with a direct human handoff); tool loop per turn ≤ 4;
- Retrieval/LLM exceptions are always converted into an `error` event; the session never crashes;
- Answers on KB turns are stream-buffered and released only after verification passes (chain-of-thought reasoning may stream directly; answers may not);
- All 16 KB entries are fictional (SpruceTech / policy figures / 400 number), noted as illustrative in the file header.

## Acceptance

```bash
pytest -q                        # 110 passed, no key, no network
python -m cs_support_agent       # offline demo in mock mode (8803)
cd frontend && npm run build     # tsc + vite build passes
```

For the full feature map see [docs/functions/function-tree.md](docs/functions/function-tree.md) (all 6 modules are live).

## Companion Book and Chapter Mapping

> When the same case repo is later bound to other books, add a new book subsection under this section.

### Book 1: *AI Agents, Illustrated: Building Multi-Scenario Applications from Scratch* (Volume 4)

- Manuscript: xr-know-015; the Chapter 12 body code blocks anchor to this repo via `source=` anchors
- Companion version: `v2.0.0-20261006` (registry-frozen tag; the code is pinned to it)

| Chapter | Chapter Title | Source Files |
| :--- | :--- | :--- |
| 12 | Intelligent customer support | `frontend/src/api.ts` + `frontend/src/pages/Chat.tsx` + `frontend/src/pages/Knowledge.tsx` + `frontend/src/pages/Tickets.tsx` + `src/cs_support_agent/agent/graph.py` + `src/cs_support_agent/agent/prompts.py` + `src/cs_support_agent/agent/support.py` + `src/cs_support_agent/agent/tools.py` + `src/cs_support_agent/api/routes.py` + `src/cs_support_agent/config.py` + `src/cs_support_agent/kb.py` + `src/cs_support_agent/kb_seed.py` + `src/cs_support_agent/llm.py` + `src/cs_support_agent/main.py` + `src/cs_support_agent/mock_llm.py` + `src/cs_support_agent/store.py` + `src/cs_support_agent/verify.py` |
