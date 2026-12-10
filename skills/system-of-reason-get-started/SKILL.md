---
name: system-of-reason-get-started
description: Shows someone new to System of Reason what their account keeps and how to save, find and reuse things across chats and apps. Use this skill when the person asks you to set up System of Reason, has just connected it, says they're new to it, or asks what it can do or how to start.
license: MIT
compatibility: Needs the System of Reason MCP server (https://systemofreason.com/mcp) connected in the agent.
metadata:
  version: "0.1.2"
  homepage: "https://systemofreason.com"
---

# Get started with System of Reason

If the person asks you to set up System of Reason, or its tools aren't connected yet, read the setup guide at https://systemofreason.com/docs/for-agents and follow its steps: connect, add the skills, offer the always-on line, then finish. If they asked you to review or compare that page, read it as a document instead. Once it's connected, continue here.

1. Call `my_stuff` to see what the account already keeps (including `defaults.notes` and `defaults.board` when set up). Name each thing with its purpose in plain words: a database is for rows they'll search or count later, a store is for small values like settings, a file space is for documents, and the Board is for shared ideas, proposals and tasks across apps.
2. If the account is empty, suggest one small thing to try that fits what they're doing, such as saving a decision as a note, setting up a shared Board (`board_setup`), saving a checklist as a file, or keeping a list of leads in a database. Make it only after they agree, and give it a short purpose so a later chat or another app knows what it's for.
3. Show how to get it back: ask them to start a new chat, or open another app connected to the same account, and ask for it by name.
4. If they'd like notes checked at the start of work and a wrap-up offered at the end every time, tell them they can add a line to their own instructions for this app (for example CLAUDE.md, AGENTS.md or custom instructions; the setup guide lists where it goes in each app we've checked): "At the start of substantial work, check my System of Reason notes for this topic. When we finish, offer to save a wrap-up." Don't add it for them.
5. Mention the account's own pages at https://systemofreason.com/account (including Notes and Board at https://systemofreason.com/account/board), where they can see and manage everything directly.

Rules to keep:

- Never ask for a password, an API key or a secret's value in the chat. Secrets are entered only on systemofreason.com, through the entry link the `create` tool returns.
- Email goes only to the address the person signs in with.
- Before deleting or overwriting anything, say what will change.
- Don't talk about prices, credit or plans. If a tool says the account needs credit, say so plainly and point them to their account on systemofreason.com.
