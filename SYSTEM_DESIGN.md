# Veda: system design

Veda turns lectures into study notes and lets students shape them by chatting. The whiteboard below covers
requirements, entities, API and the high-level design; the deep dives follow.

Setup is in the [README](README.md). A shorter tour is in [DESIGN-PUBLIC.md](DESIGN-PUBLIC.md).

---

## Requirements

<img width="809" height="215" alt="Screenshot 2026-11-27 at 8 39 54 PM" src="https://github.com/user-attachments/assets/f481fd51-a857-4c0b-8b0a-e6731ad50b7d" />

## Entities and API

<img width="587" height="408" alt="Screenshot 2026-11-27 at 8 40 04 PM" src="https://github.com/user-attachments/assets/02c2115b-d56c-4306-86e9-b73b54279b62" />

## High-level design

<img width="890" height="670" alt="Screenshot 2026-11-27 at 8 40 13 PM" src="https://github.com/user-attachments/assets/b8fedd18-eb57-4977-820c-fcd027ee67b0" />

---

## Deep dives

Each deep dive answers one or more of the requirements above.

### 1. Live recording without losing audio or transcript

*Requirements: record live audio and get notes (1); no lost audio; no lost transcript.*

```mermaid
flowchart LR
  MIC["Microphone"] --> WS["Server relay"] --> STT["Soniox<br/>Grok fallback"]
  MIC --> IDB[("IndexedDB copy")]
  IDB -->|"gap or crash"| FILE["Sent as a file later"]
  STT -->|"text"| B["Browser"] -->|"PATCH draft/append"| DB[("Postgres")]
```

**No lost audio.**

- **Every audio chunk is also saved on the device** (IndexedDB). If the socket drops, recording continues locally and
  the missed stretch is transcribed as a file at Stop, then put back where the gap was.
- **Phones don't stream at all.** They lose signal and lock screens, so audio is cut into 3-minute files sent in order.
- **Two speech providers, each the other's backup.** A provider that just failed is skipped for a minute.
- Anything still untranscribed leaves a marker in the text and a **Fill in** button; the audio stays on the device until
  it's done.

**No lost transcript.** The speech provider sends text back in two kinds:

- **Guess:** "the mitochondria is the power..." Shown on screen at once, but it can still change.
- **Final:** "The mitochondria is the powerhouse of the cell." The phrase is finished and won't change.

The browser saves only **final** text, phrase by phrase, all through the lecture:

1. A final phrase arrives, and a save is scheduled.
2. After 1.5 seconds, everything that became final since the last save goes out in one `PATCH draft/append`. Several
   finals in a quick burst share one request.
3. The server stores it as a new row (a plain insert), so saving stays cheap however long the lecture gets.
4. If the save fails, it's retried with backoff; the unsaved text simply goes with the next attempt.

Guesses are never saved: they would be saved again once they become final. If the tab crashes 40 minutes in, the
database already holds everything up to the last final phrase. Saving only at Stop would lose all 40 minutes.

**Why relay through our server** instead of connecting the browser to the provider directly: the provider key stays
secret, and the server records how much audio was used.

### 2. Chatting that changes the notes

*Requirement: chat about the notes, ask questions or ask for changes (3).*

**Deciding when a message should edit the notes.** Editing is **an optional tool**: the chat model replies and may call
`edit_notes`. One call sees the whole conversation (so "yes" after an offer works), and the model doesn't feel pressure
to produce a document when the message is only a question. An eval measures the edit-or-not decision. Recordings never
need this decision: a lecturer saying "remove that"
isn't a request.

**Editing without damaging the rest.** Asking the model for "the whole new document" lets it quietly reword or drop
other parts, costs output tokens for text that didn't change, and leaves nothing stable for slides or links to point at.

| Approach | Issue |
| --- | --- |
| Return the full document | Silent damage; expensive output |
| Unified diff / patch | Models get line numbers and context wrong; patches fail |
| Search and replace | Needs exact quotes; ambiguous with repeated text |
| One DB row per block | Position columns and renumbering, for queries the app never makes |
| **Keyed blocks (chosen)** | Model copies short keys like `b14`, which it does reliably |

The notes are a JSON array of `{key, md}` blocks in one `jsonb` column; array order is document order. The model
returns `replace b3`, `insert after b4`, `delete b5`. Code checks every edit (keys exist, none named twice) and applies
them; unnamed blocks are untouched. Keys are never reused, so slides and links stay valid.

A bad answer gets **one retry** with the exact error. If it fails again, a full rewrite is allowed but refused if a
heading disappeared or the text shrank below 80%.

### 3. Placing slides in the notes

*Requirement: upload slides and have them placed in the notes (4).*

- The PDF goes to blob storage; the database keeps only each slide's metadata and the block it sits after
  (`anchor_block`). The browser loads images through short-lived signed URLs.
- The model must **quote the section it chose**, and code checks the quote is really there. This stops a slide
  on a topic the lecture never covered from landing under the nearest familiar section.
- **Deck order is enforced in code**, keeping the largest in-order set of placements.
- Slides placed by hand are never moved by the AI.

### 4. Responsive, not real-time

*Requirement: replies and notes in a few seconds.*

The time goes into the model, so the work is to send it less and to move slow work out of the reply.

| Context | Strategy |
| --- | --- |
| Chat history | Last 8 messages; older ones summarized in the background |
| The lecture | Only the most relevant pieces, within a budget |
| Other lectures | The most relevant sections of their notes, only when the chat asks |
| Prompt layout | Fixed text first, changing text last, so the provider's prompt cache hits |

**Relevance is TF-IDF word overlap, not embeddings.** Questions about a lecture usually reuse its words, and this needs
no extra model calls or vector store. Its weakness is paraphrase. Block actions send at most 25,000 tokens of context.

**Slow work runs after the reply.** Slide placement runs once the reply is back, in parallel batches (about 10 s for 77
slides). Memory and summaries are background jobs.

### 5. Consistent notes

*Requirement: one Postgres database, strongly consistent.*

**Changes made during a turn.** A turn waits seconds on the model. Meanwhile the user may press a button on the notes.

- **Lock for the whole turn?** Every other action would wait on the model, and holding a DB lock across an outside
  call is a classic mistake.
- **Last write wins?** Silently loses the other change.
- **Chosen: optimistic concurrency.** The notes carry a change counter. The turn remembers the number it read and only
  locks the row while saving (`SELECT ... FOR NO KEY UPDATE`). Edits by key usually still apply on top of the newer
  notes; a full rewrite based on old notes is refused.

Background jobs (slide placement, memory) use the same idea: write only if the counter is unchanged. A stale job's
result is dropped and redone on the next turn.

**Retries without double work.** The browser makes a **request key** per send and reuses it on retry. The server claims
it before any paid work:

- finished already: return the saved result;
- still running: wait for it;
- running for 30+ minutes: take it over (the first attempt died).

The key is completed in the same transaction as the work, so a network blip plus "Send again" never produces two
replies or two bills.

A failed turn is undone completely: the user's message is removed and the text goes back in the box. The server always
gives up before the browser does, so it settles the outcome first.


