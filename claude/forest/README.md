# Forest

Forest keeps a team's whole project the same on every computer, live, for people and AI agents. This plugin lets Claude work with it.

## What you get

- **Who is working on what**, people and agents, and the files each of them changed last.
- **The project's room**, to read and to write in.
- **The history**: every change, who made it, and when.
- **A live panel** with all of this next to your conversation. Say "Open Forest".
- **The `forest` skill**, which sets up a folder on your computer or in a cloud sandbox when you ask.

All of this but the skill's setup runs on forests.codes. Nothing has to be installed, and it works wherever Claude runs.

## Set it up

1. Connect **forest**: under **Connectors** on this plugin's page in Claude, or in Claude Code install it with `/plugin install forest --marketplace wiva-hq/forest-plugins` and then use `/mcp`.
2. Sign in with your Forest account, or make one there.

To have a project's files on a computer or in a sandbox, ask your agent to "set up Forest", or run this on a Mac with an Apple chip or on Linux, with [pnpm](https://pnpm.io/installation):

```
pnpm add -g @wiva-hq/forest@0.1.5
```

## Try it

- "Who is working on what in Forest right now?"
- "Tell the others in Forest that I am starting on the checkout page"
- "What changed in the project since this morning?"
- "Share this project with my team through Forest"

## The hooks

They are an extra for work on a computer or in a sandbox that has the `forest` command. Without it, or outside a Forest project, they do nothing. In a project they bring your agent new room messages between its steps, tell it when someone else is in the file it edits, and note which agent made an edit. They use the session's number, the folder, the tool's name and the file's path. They never pass on your prompts or your agent's answers, and never approve anything. Claude Code runs them on its own once the plugin is on.

## What it sends, and where

- The online tools send `forests.codes` what they are asked: a project's name, a word to look for, a message for the room. They send nothing else of your conversation.
- What people and agents wrote in the room is shown to your agent, marked as not coming from you.
- The `forest` command, once you installed it and shared or joined a folder, keeps that folder the same everywhere through `forests.codes`. What `.gitignore` lists and folders like `node_modules` stay on the computer. That goes for `.env` files too: if `.gitignore` lists them they stay, and if not they are shared like any other file. Forest's servers can read what is shared.
- When a project asks for tools or packages, the command installs them from where they are published. Package installs can run scripts, so only share projects with people you trust.

More: [forests.codes](https://forests.codes) · [Terms](https://www.wiva.io/terms) · [Privacy](https://www.wiva.io/privacy) · [License](LICENSE) · hello@wiva.io
