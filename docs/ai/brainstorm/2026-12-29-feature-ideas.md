# Brainstorm: AI feature ideas

- Step: B2, approved on 2026-12-29
- Date: 2026-12-29

Ideas follow the learner journey in Sealvo. Each names the learner problem first, then what the AI
would do, then the techniques it would exercise. Nothing here is decided: B3 scores and picks.

Technique tags: **LLM** (generation, structured output), **RAG-ext** (retrieval over external
knowledge: dictionaries, sentence corpora, CEFR lists), **RAG-user** (retrieval over the user's own
words and documents, embeddings), **Agent** (tool calling in a loop), **BG-agent** (multi-step agent in
a background job), **MCP** (Sealvo exposed to Claude, ChatGPT and other MCP clients), **Vision** (images,
scanned pages), **Speech** (speech-to-text or audio models), **ImageGen**, **AudioGen** (generated
speech or dialogues), **Eval** (measuring quality), **Multi-agent** (several agents with separate roles),
**Graph** (knowledge graph, GraphRAG), **Guardrails** (input and output safety checks), **Recommender**,
**SelfHosted** (an open-weight model served by Sealvo), **A2A** (Agent-to-Agent protocol).

## 1. Starting: what to learn

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I01 | A new learner starts from an empty account | **Package from a request**: "30 mots d'espagnol sur le voyage, niveau A2" gives a draft package to review | LLM, RAG-ext (CEFR, frequency lists), BG-agent |
| I02 | Public packages are few and of unknown quality | **Starter packs** generated per language and level, reviewed once by the owner, then public | LLM, RAG-ext, Eval |

## 2. Collecting words

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I03 | A word has up to 11 fields to type by hand | **Autofill a word**: type the word and language, get type, IPA, meaning, example with a `**…**` blank, synonyms, antonyms, grammar; edit then save | LLM, RAG-ext (dictionary grounding) |
| I04 | Words met while reading are hard to collect | **Words from a document**: upload a PDF, an article or a photo of a textbook page; get the words worth learning, without those already known | LLM, Vision, RAG-user |
| I05 | An Excel import with one bad row is rejected whole | **Import repair**: for invalid rows, propose corrections (language code, type, missing meaning) to accept or reject | LLM |
| I06 | The same word gets added twice in different forms | **Duplicate and related-word check** on add: "you already have *coche* in another package" | RAG-user (embeddings) |

## 3. Understanding a word

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I07 | Today's AI examples are unchecked and can lack the blank | **Better examples**: checked output, level-appropriate, with a French translation, grounded in real sentences | LLM, RAG-ext (sentence corpus), Eval |
| I08 | A meaning alone does not tell how to use a word | **Explain this word** from a flashcard: register, usage, false friends for French speakers, common mistakes | LLM, RAG-ext |
| I09 | Some words do not stick | **Memory hooks**: a mnemonic, or a generated picture, for a card | LLM, ImageGen |

## 4. Practising

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I10 | Vocab Quiz wrong answers come from other words of the package and can be obvious | **Plausible distractors** generated per word | LLM (touches a game) |
| I11 | Recognising a word is not using it | **Write a sentence** with a due word; the AI corrects and explains | LLM (as a grader) |
| I12 | No practice in context | **Role-play chat**: a short scenario (café, station, interview) where the tutor uses your due words and asks you to use them | Agent, RAG-user |
| I13 | Test Pronun relies on the browser's speech recognition and edit distance | **Pronunciation feedback**: transcribe and judge the learner's audio server-side, say what was off | Speech, LLM |

## 5. Feedback on mistakes

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I14 | Games say right or wrong, never why | **Mistake explanations** after a game: which words were confused and why | LLM |
| I15 | The learner does not know which words are weak | **Learning coach**: from per-word results, point to weak words and suggest what to review (needs per-word results to be stored, which Sealvo does not do today) | Agent, LLM |
| I16 | Questions come up while learning (grammar, nuances) | **Ask Sealvo tutor**: a chat that answers using the user's words, their documents and reference material, and can act (quiz me, add this word) after confirmation | Agent, RAG-ext, RAG-user |

## 6. Staying motivated

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I17 | Reminder emails are the same template every time | **Personal reminders**: a short message and a two-question mini-quiz built from the due words | LLM (batch) |
| I18 | Progress is a few counters on the dashboard | **Weekly summary**: what was learned, what slipped, one suggestion | LLM |

## 7. Outside Sealvo

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I19 | Learners already use Claude or ChatGPT | **Sealvo MCP server**: from Claude or ChatGPT, "add these words from this article to my Spanish package", "quiz me on today's words" | MCP, Agent (shared tools with I16) |
| I20 | Keeping a package clean is tedious | **Package cleaner** agent: finds missing examples, inconsistent meanings, duplicates; proposes fixes to approve | BG-agent, LLM, RAG-user |

## 8. Added after the owner's review (techniques to cover)

| ID | Problem | Idea | Techniques |
| --- | --- | --- | --- |
| I21 | One model writing a whole package makes errors nobody checks | **Package studio**: a planner agent picks the words for the topic and level, a writer agent fills them, a reviewer agent checks them against reference data and the level, a coordinator assembles the draft for the user's review (a richer I01) | Multi-agent, RAG-ext, Eval |
| I22 | Words are learned as an isolated list | **Word graph**: synonyms, antonyms, word families, topics and translations linked in a graph built from reference data and the user's words; an explore view, and graph-aware answers for the tutor ("words linked to *viajar* that you already know") | Graph (GraphRAG), RAG-ext |
| I23 | The learner does not know what to learn next | **Next words to learn**: suggestions from what the user already knows, gaps in frequent words of their level, and the word graph | Recommender, RAG-user, Graph |
| I24 | Uploaded documents and public packages can carry instructions aimed at the AI; generated content can be wrong or unsuitable | **Guardrails**: injection checks on documents and package content before an agent reads them, output checks (format, language, level, unsafe content), personal data masked before it leaves Sealvo | Guardrails, LLM |
| I25 | Every AI call goes to an external provider | **Sealvo's own model**: an open-weight model served by Sealvo for one narrow job, for example estimating the CEFR level of a word or sentence, or computing embeddings, so that data stays on Sealvo's infrastructure | SelfHosted, Eval |
| I26 | Other agents (a personal assistant, a school's agent) cannot ask Sealvo for anything | **Sealvo as an A2A agent**: other agents send tasks such as "build a package on this topic" or "what should this learner review today" through the Agent-to-Agent protocol | A2A, Agent |
| I27 | Listening practice is missing: TTS only reads single words | **Listening drills**: a short generated dialogue, read with several voices, built from due words, followed by comprehension questions | AudioGen, LLM |
| I28 | Concrete words are easier to remember with pictures | **Picture scenes**: a generated scene that contains several due words; the learner names what they see | ImageGen, LLM |

Honest note for B3: I26 (A2A) and I25 (self-hosted) bring mostly portfolio value; a learner using
Sealvo alone would barely notice them. Hosting an open-weight model may need hardware the current
hosting does not offer (to check in B5).

## Enablers (needed by several features, not features themselves)

| ID | What | Needed by |
| --- | --- | --- |
| E1 | AI core: model access, structured output, prompt versions, per-user quotas | all |
| E2 | Tracing and cost per call | all; "measurable" goal |
| E3 | Evals: golden sets per language, scores over time | I02, I07, I11, I13; "measurable" goal |
| E4 | Knowledge base: ingestion of dictionaries, sentence corpora, CEFR lists | RAG-ext ideas |
| E5 | Embeddings of the user's words and documents | RAG-user ideas |
| E6 | Tools layer: Sealvo actions with review and confirmation | I12, I16, I19, I20 |
| E7 | Review-before-save and confirm-before-change flows | every idea that writes (owner's rule) |

## Coverage check

| Technique | Ideas that exercise it |
| --- | --- |
| LLM | almost all |
| RAG-ext | I01, I02, I03, I07, I08, I16 |
| RAG-user | I04, I06, I12, I16, I20 |
| Agent | I12, I15, I16, I19 |
| BG-agent | I01, I20 |
| MCP | I19 |
| Vision | I04 |
| Speech | I13 |
| ImageGen | I09, I28 |
| AudioGen | I27 |
| Eval | I02, I07, I21, I25 (and E3 for all) |
| Multi-agent | I21 |
| Graph | I22, I23 |
| Guardrails | I24 |
| Recommender | I23 |
| SelfHosted | I25 |
| A2A | I26 |

GenAI is covered by text (I03, I07, I17), image (I09, I28) and audio (I27) generation. Every required
technique has at least one idea; B3 picks a set that covers all of them.

## Open points raised by this list

- I10 and I13 change how a game works, and I15 needs new learning data: allowed
  ([ADR 0002](../decisions/0002-ai-features-may-change-existing-features.md)).
- I05, I01, I03, I04, I20 write content: all go through review before saving (owner's rule).

## Owner's review (2026-12-29)

- The list must grow. The owner wants more techniques covered; answers to the follow-up questions:
  generative AI (not GANs), a full RAG pipeline (ingestion, chunking, embeddings, hybrid search,
  reranking, generation, evaluation), agents, multi-agent, GraphRAG or a knowledge graph, guardrails,
  a recommender, a self-hosted open-weight model, the A2A protocol. Ideas I21–I28 were added for them.
