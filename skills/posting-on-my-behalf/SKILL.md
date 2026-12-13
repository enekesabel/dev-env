---
name: posting-on-my-behalf
description: Use before posting anything on the user's behalf that someone else will read, such as a GitHub issue, comment, review, discussion, PR description or commit, a forum post, a chat message or an email.
---

# Posting on My Behalf

Every text an agent posts for the user carries a **trace**: a reader can tell that an agent wrote
it and which model. Readers weigh and answer agent-written text differently, and the user's public
record has to say who actually wrote what.

## Trace by place

| Where | Trace |
| --- | --- |
| GitHub comment, review, reply | The callout from the `leaving-pr-comments` skill, worded "responding on behalf of". |
| GitHub issue, discussion, other new post | The same callout, worded "writing on behalf of": it starts a conversation rather than answering one. |
| PR description | The harness's attribution line, such as "🤖 Generated with Claude Code". When the harness gives none, end with `🤖 Written by <model> on behalf of <user>`. |
| Commit | The harness's `Co-Authored-By` trailer. When the harness gives none, add one that names the model. |
| Anywhere else | The callout's words as the opening line, in whatever form the place renders, such as `🤖 <model> writing on behalf of <user>`. |

Name the model the way `leaving-pr-comments` says. Leave the trace out only when the user asked
for this text to be posted verbatim without one.

## Private details

Public posts get indexed and copied, and edits keep their history, so strip private details
before the first post. Check the whole text, including logs, quoted output and attachments, for:

- home-directory paths, and the username inside them;
- lists of local apps, tools, browsers or devices, such as the full `envinfo` output;
- machine and internal host names, internal URLs and links to private trackers;
- tokens, keys and anything else that grants access.

Keep what the reader needs to act on, such as version numbers and the OS.

## Done

After posting, read the post back as it renders: the trace shows at the top, or as the trailer
or footer the table names, and nothing on the private-details list remains.
