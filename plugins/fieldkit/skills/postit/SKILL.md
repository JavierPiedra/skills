---
name: postit
description: Create or update a user-authored session note as a persistent text file, attach it to Codex Sources, and import it into macOS Stickies. Explicit invocation only.
---

# Postit

Keep the user's next personal action and remaining steps available independently of the conversation.

## Save the note

1. Verify the current session's stable ID and title from trusted runtime metadata (for Codex, use `CODEX_THREAD_ID` when available). For Codex, use one deep link: `codex://threads/<verified-session-ID>`. Never repeat the ID on another line or substitute a `thread://` URL.
2. Locate the current session's persistent, writable resource or visualization directory. Use the directory supplied by the session, or verify the exact session ID in its existing Codex visualization directory. Do not use today's date to guess an existing path, a temporary directory, the project repository, or another session's directory. If no writable session resource directory is available, ask where to keep the file.
3. Create or update `postit.txt` in that directory. Read the existing file before updating it. Keep the session title, the user's next action and remaining steps, and the single deep link (or verified link/ID for another client). Use only the user's wording; do not infer tasks from earlier assistant messages. Preserve unchanged fields on partial updates. If the user supplied no note content, ask for it. Verify the saved file by reading it back.

## Show the note

In Codex, attach that existing file through the current session's **Sources → Attach Files** interface or an available supported source-attachment tool. Do not send another chat message to attach it. Inspect Sources first; if the same file is already attached, reuse it. Verify that the source opens the current file and its latest contents. If attachment creates a separate copy or cannot be refreshed without duplicates, keep the original file as authoritative and tell the user what could not be updated. Do not remove unrelated sources or attach the same file repeatedly.

On macOS, use Stickies' **File → Import Text** command to import the saved file through native computer use immediately after saving it. Leave the note visible. Do this by default unless the user explicitly asks not to show it. Do not type the note into a blank Sticky or edit its internal database. Imported notes are a presentation of the file, not a second authoritative copy. Before importing, check for an existing note for the same session; do not create a duplicate. If the existing view cannot be refreshed safely, report that limitation. Verify the imported text is visible before confirming.

Return the file path and verified Sources/Stickies state briefly. If a display interface is unavailable, the saved file is still useful; say what remains unverified.

Never change a note automatically as work progresses, execute its steps, or upload it to a repository or external service.
