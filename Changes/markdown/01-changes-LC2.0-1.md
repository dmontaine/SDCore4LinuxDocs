Title: Changes in LC2.0-1
Subtitle: What was added, changed and removed since LC2.0-0 (23 November 2026), by section and in alphabetical order.
Columns: 23 11 66

**This is the list of what changed between LC2.0-0 (23 November 2026) and LC2.0-1.** The release changelog
(`sdsys/changelog`) has the full story of each change: what it does, why, and what it does not do. This document
is the short form. LC2.0-1 is released together with SD Core Solo for Linux LS2.0-1 and the two Windows versions.

## How to read it

- Every row is one thing that was **added**, **changed** or **removed**. A fix is a change.
- The rows are grouped into sections, and **within each section they are in alphabetical order**.
- A row is one or two lines. The User and Administrator manuals have the detail; so does the changelog.
- Names are in lower case as SD writes them.
- Everything that lets something reach beyond a program's own account, or leave the machine, is **off as delivered**.
  The administrator turns it on, account by account, and can turn it off again.

## Read this first: changes that alter what an existing system does

| Name | Change | What |
|---|---|---|
| A fresh install | Changed | has **no ssh server** (unless one was already installed) and **no API** when the defaults are taken; each is one of three choices in the installer |
| The administrator pages' confirm box | Changed | asked you to type a name, a word or a number after Run before a delete, a restore, a logout or opening a door; now **Run in the box is the one step**. Cancel is still the default, so Enter alone never runs anything |

## Sections

ADMIN, TOOLS, REMOVED.

## ADMIN

| Name | Change | What |
|---|---|---|
| `deletesdcore.sh` end of the uninstall | Changed | no longer asks "Restart computer now?"; it says to sign out and back in before installing SD Core again |
| `installsdcore.sh` API question | Changed | one question with three choices: no API, local API access only, local and remote API access; no API is the default |
| `installsdcore.sh` confirmation | Changed | "Continue? (y/N)" was asked before the questions; it is now asked after them, below a summary of the answers; Enter still installs nothing |
| `installsdcore.sh` end of the install | Changed | says SIGN OUT AND BACK IN only when the install has just added you to `sdusers`; otherwise tells you to open a terminal and enter `sd` |
| `installsdcore.sh` ssh question | Changed | one question with three choices: no ssh server, local ssh access only, local and remote ssh access; when an ssh server is already installed only the last two are offered and it is never removed; the tightest is the default |
| `installsdcore.sh` local ssh access only | Changed | an ssh server the installer adds listens on this computer only (127.0.0.1 and ::1); a server that was already installed is left as it was |
| `installsdcore.sh` ssh server package | Changed | the ssh server is no longer installed with the build packages; it is installed only when local or remote ssh is chosen |
| `remote.ssh` | Changed | `on` first lets an ssh server the installer made local-only listen for other computers again; with no word it shows where the server listens |

## TOOLS

| Name | Change | What |
|---|---|---|
| `!tkconfirm` | Changed | its third argument (the name to type) is ignored and `res` is never `wrong`; a program's seven-argument call is unchanged |
| `tool.accounts` delete | Changed | a user account's dialog asks only whether its home directory is kept or removed, and Run; any other account gets the Run / Cancel box; no name is typed |
| `tool.ai`, `tool.backups`, `tool.bulk`, `tool.catalog`, `tool.dict`, `tool.entries`, `tool.files`, `tool.gates`, `tool.jobs`, `tool.menus`, `tool.query`, `tool.remote`, `tool.sessions`, `tool.voc` | Changed | the box that showed the command asks nothing more: no name, word or number is typed before it runs |

## REMOVED

| Name | Change | What |
|---|---|---|
| Messages 11810 and 11813 | Removed | "nothing was run: what was typed is not ..." and "type ... to run it", which only the typed-name step used |
| The installer's "Restart Computer?" | Removed | the installer no longer offers to reboot; a new group needs only a fresh login, which it tells you about when needed |
| The typed-name step of the confirm box | Removed | the second box that asked for a name after Run; Run is the one step |
