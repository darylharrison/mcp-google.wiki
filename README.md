# mcp-google

mcp-google is a personal tool that lets the owner's AI assistant work
with their own Gmail, Google Docs, and Google Sheets. It runs on a server
on the owner's home network. It is not offered to anyone else.

## What it does

It exposes exactly six operations:

- `docs.read` — read a Google Doc
- `docs.edit` — edit a Google Doc
- `sheets.read` — read a Google Sheet
- `sheets.edit` — edit a Google Sheet
- `mail.read` — list and read Gmail messages
- `mail.draft_reply` — create a reply draft (never sends)

There is no send tool and no Drive tool. Documents and spreadsheets are
accessible only if the owner has added their IDs to an explicit allowlist;
everything else is denied before any Google API call is made. Gmail access
is limited to messages carrying one owner-chosen label; a message without
that label is never returned.

## Privacy policy

**What is accessed.** Only the owner's own Gmail messages carrying the
chosen label, and the owner's own Google Docs and Sheets whose IDs are on
the allowlist. Nothing else is read, and nothing is read from anyone else's
account.

**Where data goes.** Data stays on the owner's home server. The assistant
reaches it only through the private MCP endpoint on the owner's own
network. No data is sent to any third party, no analytics are collected,
and no data is sold or shared.

**Credentials.** The Google OAuth token lives only on the home server,
stored with owner-only file permissions, and is never copied elsewhere. An
audit log on the same server records which operations ran and whether they
were allowed; it never contains message or document content.

**Revocation and deletion.** Access can be revoked at any time at
myaccount.google.com → Security → Third-party access. Deleting the token
and credentials files on the home server removes all stored access.

**Changes.** This is a personal tool used only by its owner. This page
will be updated if the tool's behavior changes.
