---
name: postit
description: Create or update a user-authored note for the current Codex or Claude session in macOS Stickies. Explicit invocation only.
---

# Postit

Keep the user's next personal action and remaining steps visible outside the conversation, so they can return without reconstructing their original intent.

## Save a note

1. Identify the current session's stable ID and title from trusted runtime metadata (for Codex, use `CODEX_THREAD_ID` when available). For Codex, construct the session deep link as `codex://threads/<verified-session-ID>`; use it as the note's unique identifier. For another client, use its verified session link or stable ID. If you cannot verify the identity, ask rather than guess.
2. Use the user's own note and remaining steps. If no content was supplied, ask what they want to leave for themselves. Preserve their wording; do not derive steps from the assistant's plan, mark steps done, or add suggestions unless explicitly requested. On a partial update, preserve the other fields of the existing note.
3. Use the available native macOS computer-use interface to open Stickies (com.apple.Stickies). Find the note by its exact session ID or deep link in the note text, using Stickies' search or inspecting visible notes as needed. Update only the uniquely matching note, or create a new note if you verified it does not exist. If identity or matching is ambiguous, stop and ask. Stickies does not expose a verified note-editing API; use its UI rather than modifying its internal database.
4. Use a simple layout: session title first, then **Next action**, **Remaining steps**, and the single session deep link (or stable ID if no link is available). For Codex, never duplicate the ID on a separate line or substitute a `thread://` URL. Preserve user-supplied order and wording. Focus the actual note editor, not the Find field, before inserting text. Verify the complete content is visibly present in the intended note, including the link, and leave that note open. If the editor is empty, retry only in that same verified note; do not create a duplicate. Do not claim success from a paste command alone.

The note is a message from the user to their future self, not a task for the agent. Never edit it automatically as the session progresses. Do not execute the steps, change other notes, or upload the note to a repository or external service.

If macOS Stickies or native computer use is unavailable, explain the limitation without claiming the note was saved.
