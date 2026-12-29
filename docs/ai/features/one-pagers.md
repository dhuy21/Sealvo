# Feature one-pagers

- Step: B4, one-pagers ([ADR 0004](../decisions/0004-plan-wave-by-wave.md)), approved on 2026-12-29
- Date: 2026-12-29

One short summary per selected feature ([ADR 0003](../decisions/0003-first-feature-selection.md)).
Detailed specs are written wave by wave in `features/Inn-name.md`. Rules that hold for every feature:

- The AI never saves content the user has not reviewed, and never changes or deletes data without
  asking ([context](../context.md#goals)). What the AI writes is a suggestion until the user accepts
  it ([ADR 0007](../decisions/0007-ai-content-is-a-suggestion-until-accepted.md)).
- Meanings, translations and explanations are written in the user's explanation language, French by
  default ([ADR 0008](../decisions/0008-explanation-language-is-a-user-setting.md)).
- What the AI produced is labelled, and chats say they are AI ([ADR 0005](../decisions/0005-ai-transparency.md)).
- Quality is measured on the eval languages first ([ADR 0006](../decisions/0006-eval-languages-first.md)).

## Wave 1: AI core and quick wins

### I07. Better examples

- **Detailed spec:** [I07-better-examples.md](I07-better-examples.md). "At a fitting level" was
  dropped on 2026-12-29: Sealvo stores no learner level.
- **Problem:** today's generated examples are not checked: one can miss the `**…**` blank that Phrase
  Completion needs, and a learner in France may not understand it.
- **Story:** as a learner, each word I add gets an example sentence in the word's language, with the
  target word marked and a translation in my explanation language; I can accept, edit, regenerate or
  reject it.
- **Scope:** the existing triggers (add, import, edit); output checks (blank present, right language,
  length); a translation stored and shown on the flashcard; suggestions to accept per word or for a
  whole package; a regenerate action.
- **Out of scope:** grounding in real sentences (wave 2).
- **Changes to existing features:** the current enrichment writes suggestions instead of saving into
  the word, and never replaces an example the user wrote
  ([ADR 0007](../decisions/0007-ai-content-is-a-suggestion-until-accepted.md)); a new translation
  field; the flashcard shows it; Phrase Completion uses accepted examples only.
- **Measures:** share of examples that pass the checks; judge pass rate on the golden sets;
  regenerate rate.
- **Needs:** E1 core, E2 tracing, E3 evals.

### I03. Autofill a word

- **Detailed spec:** [I03-autofill-word.md](I03-autofill-word.md).
- **Problem:** a word has up to 11 fields typed by hand.
- **Story:** in the add-words form I type a word and pick its language, press "Remplir avec l'IA", and
  the fields fill in; I edit and save.
- **Scope:** each card of the add-words form; when a word has several senses, the AI offers them and I
  pick one; fields stay editable.
- **Out of scope:** grounding in dictionary data (wave 2); autofill inside the Excel import.
- **Changes to existing features:** the add-words form gets the action and a "generated" marker.
- **Measures:** time to add ten words before and after; share of fields kept without edits; accuracy
  of type, pronunciation and meaning on the golden sets.
- **Needs:** E1, E2, E3, and the explanation-language setting
  ([ADR 0008](../decisions/0008-explanation-language-is-a-user-setting.md)).

## Wave 2: RAG pipeline

The wave builds the knowledge base (E4: dictionary entries, sentence corpora, CEFR lists) and the
user embeddings (E5). I03 and I07 then draw on real data: dictionary senses for autofill, real
sentences for examples.

### I04. Words from a document (with I06 duplicate check)

- **Problem:** new words come from articles and PDFs; copying them into Sealvo is slow.
- **Story:** I upload a PDF or a photo, or paste text, and pick the language and package; Sealvo lists
  the words worth learning with their sentence from the document, hides those I already have (or near
  duplicates), I tick the ones I want, they are filled in (I03) and saved after my review.
- **Scope:** PDF, images, pasted text; duplicate detection against all my packages.
- **Out of scope:** audio and video; web page fetching (later).
- **Measures:** share of proposed words I keep; duplicate detection accuracy; time from document to
  saved words.
- **Needs:** E4, E5, I24. Privacy: what is kept of the document is decided in the detailed spec.

### I24. Guardrails

- **Problem:** documents and public packages can carry instructions aimed at the AI; outputs can be
  wrong or unsuitable; personal data leaves Sealvo with every call.
- **Story:** as the owner, I know that outside content is checked before an AI reads it, outputs are
  validated before they are shown, and personal data is masked in what leaves Sealvo.
- **Scope:** injection checks on documents and package content; output checks (format, language,
  level, unsafe content); masking in traces; French messages when something is blocked; a log of
  blocked events.
- **Measures:** pass rate on an attack test set; false-positive rate on normal content.

## Wave 3: agents and practice

The wave builds the tools layer (E6): Sealvo actions an agent may call, scoped to the user, with
confirmation before any change.

### I16. Ask Sealvo tutor (with I08 explain this word)

- **Problem:** questions come up while learning and nobody answers them.
- **Story:** from any page, or from "Expliquer ce mot" on a flashcard, I open a chat and ask in French;
  the tutor answers from my words, my documents and reference data, cites where the answer comes
  from, and can quiz me, add a word or draft a package after I confirm.
- **Measures:** correctness and groundedness on an eval set; share of proposed actions I confirm; how
  often I use it.

### I11. Write a sentence

- **Problem:** recognising a word is not being able to use it.
- **Story:** I get one of my due words, write a sentence with it; the AI says whether it is right,
  corrects it, explains in French and offers a more natural version.
- **Open point:** does this practice count toward level promotion? (detailed spec, ADR 0002 allows it)
- **Measures:** agreement of the AI grader with human labels (true-positive and true-negative rates).

### I12. Role-play chat

- **Problem:** words are never practised in a conversation.
- **Story:** I pick a scenario (café, hotel, job interview) and a language; the AI plays a role, uses my
  due words and pushes me to use them; at the end I see which words I used well and my mistakes.
- **Out of scope:** real-time voice; reading the AI's lines aloud with TTS is a possible option.
- **Measures:** share of due words used per session; sessions per week.

### I27. Listening drills

- **Problem:** Sealvo reads single words aloud but never trains listening.
- **Story:** the AI writes a short dialogue at my level with my due words, read by two voices; I can
  replay it slower, answer three questions, then see the transcript.
- **Measures:** quality of dialogues and questions on an eval set; drills finished.

## Wave 4: multi-agent, graph, speech

### I21. Package studio (with I01 package from a request)

- **Problem:** starting a topic means building a package from nothing, and one model writing it alone
  makes errors nobody checks.
- **Story:** I type "30 mots d'espagnol sur le voyage, niveau A2"; a background job runs a planner, a
  writer and a reviewer agent; I follow the progress like an import and get a draft package to edit
  and accept.
- **Measures:** errors caught by the reviewer agent; share of words I accept; time to a usable package.

### I22. Word graph

- **Problem:** words are learned as an isolated list.
- **Story:** on a word I see its synonyms, antonyms, word family, topic and translations, and which of
  them I already know; I can add related words; the tutor uses the graph in its answers.
- **Measures:** share of my words with links; how often related words are added.

### I23. Next words to learn

- **Problem:** I do not know what to learn next.
- **Story:** the dashboard suggests words per language: frequent words at my level that I do not have,
  words linked to ones I know; I add them after review.
- **Measures:** share of suggestions accepted.

### I09. Memory hooks

- **Problem:** some words do not stick.
- **Story:** on a hard flashcard I ask for a memory hook: a mnemonic in French and, if I want, a
  generated picture; I keep it or not, and it is shown on the card.
- **Measures:** share of hooks kept; recall of words with a hook against those without (needs
  per-word results).

### I13. Pronunciation feedback

- **Problem:** Test Pronun relies on the browser's recognition and an edit distance, and does not say
  what was wrong.
- **Story:** in Test Pronun my recording is judged by Sealvo: a score per word, which sounds were off,
  a tip in French.
- **Changes to existing features:** Test Pronun scoring (ADR 0002). Recordings are not kept.
- **Measures:** agreement with human judgement on a sample.

## Wave 5: open to other systems

### I19. MCP server

- **Problem:** I use Claude and ChatGPT every day, but they cannot reach my Sealvo account.
- **Story:** I connect Sealvo once from Claude or ChatGPT and approve access; then I ask "add these words
  from this article to my Spanish package" or "quiz me on today's words"; changes ask me to confirm;
  I can revoke access from the dashboard.
- **Measures:** works from Claude and ChatGPT; passes a security test list.
- **Needs:** the tools layer (E6).

### I26. Sealvo as an A2A agent

- **Problem:** other agents cannot hand Sealvo a task.
- **Story:** another agent, acting for me with my authorisation, asks Sealvo to "build a package on
  this topic" or "say what I should review today", and gets the result or the job status.
- **Note:** chosen for coverage; the protocol's maturity is checked in B5.

### I25. Sealvo's own model

- **Problem:** every AI call goes to an outside provider.
- **Story:** one narrow job is done by an open-weight model that Sealvo serves itself, for example
  estimating the CEFR level of a word or sentence (useful to I07 and I23), compared on the evals with
  a hosted model.
- **Note:** chosen for coverage; the hardware it needs is checked in B5.
