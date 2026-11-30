# Technical overview

The browser prototype checks a pasted notice against three built-in sample retention approvals. It requires one identifiable record set and a supported notice stating the new operative period in whole days. If the record set matches exactly one sample approval, it compares the new period with the approved cap.

A matched result identifies the approval and revision and quotes both the approval and the notice. For a breach it also drafts a question for the owner. Unclear scope, qualified wording, or no unique match stops the comparison. Matched results can be exported locally in the browser.

There is no backend, live approval store, automatic monitoring, or notification delivery in this prototype. Owner actions in the walkthrough are simulations.
