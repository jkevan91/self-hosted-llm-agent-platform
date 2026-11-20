# vaultctl: the agent's notes, with an inbox it can't skip

> The agent can search its knowledge notes and write new ones. New notes go to an inbox, and a
> human decides what gets promoted into the notes the agent actually trusts.

**Risk class:** write-limited · inbox only, human promotes

*(Short page for now. A fuller write-up is coming.)*

---

## In plain English

Each agent has a vault of markdown notes (things it has learned, reference material, how-tos). It
can search and read them. When it learns something new it can write a note, but that note lands
in an inbox, not in the vault proper.

A human looks at the inbox and approves or rejects each note. Until a note is approved, the agent
can't find it again in search. That matters because anything the agent writes could have been
shaped by something it read, and a note it can search later becomes something it trusts later.

## How it's used

- *"What do my notes say about X?"* → a search across the approved notes.
- The agent finishes a piece of work → it files a note to its inbox, and the reply says the note
  won't be searchable until it's approved.
- A daily digest of new inbox notes goes out to a channel the agent itself can't read. Decisions
  come back through a host-side command, never through the agent.

## Safety model

- **Inbox-only writes are enforced twice.** The server picks the write path (the agent never
  names one), and the kernel backs it up: the vault is mounted read-only and only the inbox is
  writable.
- **Unreviewed and rejected notes are quarantined from search and read.** The check runs on the
  resolved path, so a path trick can't reach them.
- **Rate and size limits** on writes, per agent.
- **One token per agent.** The server stores only hashes of them.

## Engineering notes

The first version indexed every folder in the vault, inbox and rejects included. So an agent could
search notes nobody had reviewed, and also the rejected ones (one of those was a deliberate
prompt-injection test note). The fix quarantines both folders on the resolved path, and a live
smoke test checks it after every deploy.
