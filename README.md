# Decision Memory

Decision Memory flags when a change puts a prior approval in doubt. It shows the condition, quotes the evidence, and asks the owner what to do next. It does not change the approval.

**[Try the live prototype](https://inceptal-ai.github.io/decision-memory/)** · **[See an example review packet](examples/sample-review-packet.txt)**

## Try it in a minute

1. Open the demo and select **Find and check approval** with the prefilled Topaz Inbox notice.
2. The prototype finds approval `DM-001`, revision 1. The notice says **31 days** and the approval caps retention at **24 days**. The approval remains active and unchanged.
3. Select **Download matched review packet** to see the two source excerpts and the question for the owner.

For a contrast, paste `Topaz Inbox will now retain records for 31 days, including backups.` The prototype asks whether backups fall within the approval’s scope and does not compare the periods.

## Where this could help

**Illustrative scenario:** Legal approves keeping customer support chatbot transcripts for at most 30 days. A later settings change proposes keeping the same transcripts for 180 days. Decision Memory would show the approval and proposed change side by side so the owner can decide whether to keep the 30-day limit or submit the change for a new approval. This is an example of the workflow, not a live integration or a legal determination. The Topaz walkthrough above is the working demo.

## What’s here

- [Technical overview](docs/technical-overview.md) — what the prototype does and when it stops.
- [Test results](docs/test-results.md) — internal synthetic tests and what remains unproven.
- [Roadmap](docs/roadmap.md) — what we would build next, separate from what exists today.

This repository contains the browser prototype, documentation, and a synthetic example. It does not contain the planned private application. The prototype uses sample records only; nothing is sent, and no approval is changed.
