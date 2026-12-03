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
| `delete` of a program | Changed | **also deletes its compiled program, its local catalog entries in the VOC and its private catalog entry**, each said; a program in the global catalog is refused to anyone but the administrator (13052), whose delete removes the global entry too; `all` does the same |
| `delete.file` | Changed | **refuses `bp`, `bp.out`, `$hold` and `$savedlists`** (data and dictionary), by name or through another VOC entry pointing at them, as it refuses `voc` and `$acc`; they go only with `delete.account` |
| `logto` | Changed | the session is **exactly the entered account**: its edit switches (`voc`, `bp`, `dict`) are loaded too, which before stayed those of the account signed on to; a member of a group account has the group account's |
| `logto` from SDSYS | Changed | in the entered account the administrator's rights are off, and `sh` and `os.execute` stay off whatever the account allows; `logto sdsys` typed at the prompt brings them back, and a `logto` run by a program there is refused (14190) |
| The administrator pages' confirm box | Changed | asked you to type a name, a word or a number after Run before a delete, a restore, a logout or opening a door; now **Run in the box is the one step**. Cancel is still the default, so Enter alone never runs anything |

## Sections

ADMIN, TOOLS, REMOVED.

## ADMIN

| Name | Change | What |
|---|---|---|
| `copy.to.account` | Added | the administrator copies one VOC entry, dictionary item or program from one account into the file of the same name in another; replaces only with `replace`, keeping the old one for undo; a program is compiled there by `run.in`; the file and the program may be named in either case, as `run.in` takes them |
| `create.account group` | Changed | takes `sh-on` and `os-on`, off unless typed; every member who enters the account then has the shell and `os.execute` there, as their own Linux user |
| `deletesdcore.sh` API firewall rule | Changed | kept with the configuration: an uninstall that keeps it leaves the rule for port 4247 (ufw, or each firewalld zone) as it is; it is removed only with the configuration |
| `deletesdcore.sh` end of the uninstall | Changed | no longer asks "Restart computer now?"; it says to sign out and back in before installing SD Core again |
| Files SDSYS makes in an account | Changed | belong to that account: a user account's are given to its own Linux user, a group account's keep `sdsys` as owner with the group's read and write; at the master files page's writes, a copy, `run.in`'s compile and `load.examples` |
| `installsdcore.sh` API question | Changed | one question with three choices: no API, local API access only, local and remote API access; no API is the default |
| `installsdcore.sh` confirmation | Changed | "Continue? (y/N)" was asked before the questions; it is now asked after them, below a summary of the answers; Enter still installs nothing |
| `installsdcore.sh` end of the install | Changed | says SIGN OUT AND BACK IN only when the install has just added you to `sdusers`; otherwise tells you to open a terminal and enter `sd` |
| `installsdcore.sh` ssh question | Changed | one question with three choices: no ssh server, local ssh access only, local and remote ssh access; when an ssh server is already installed only the last two are offered and it is never removed; the tightest is the default |
| `installsdcore.sh` firewall rules | Changed | with firewalld, "local and remote" adds the port to every active zone, not only the default one; a reinstall after an uninstall that kept the configuration puts back only the zones (or ufw addresses) the administrator left open |
| `installsdcore.sh` local and remote ssh access | Changed | a reinstall takes out SD's local-only file the uninstaller kept, so sshd listens for other computers; if it still listens on this computer only, or the rule for port 22 could not be added, the summary says so in red with `remote.ssh on`, where it used to say ENABLED |
| `installsdcore.sh` local ssh access only | Changed | an ssh server the installer adds listens on this computer only (127.0.0.1 and ::1); a server that was already installed is left as it was |
| `installsdcore.sh` ssh server package | Changed | the ssh server is no longer installed with the build packages; it is installed only when local or remote ssh is chosen |
| `installsdcore.sh` the user `sdrunin` | Added | a system user with no sign-in, which a group account's program runs as under `run.in run` and `run.in debug`; removed by the uninstaller with the accounts |
| `load.examples`, `remove.examples`, `load.help` | Changed | reach another account from SDSYS by its register path, and compile there with `run.in`, instead of using `logto` and coming back |
| `modify.account` `sh-on`, `os-on` | Changed | accepted for a group account, which refused them; an `other` account is still refused (10105) |
| `remote.api` | Changed | `on` opens port 4247 in every active firewalld zone, not only the default one, and `local` / `off` close only the zones it opened; the report says "OFF on some networks" and names a zone without the port, or "ON for some addresses only" for ufw narrowed by address; a narrowing the administrator made by hand is kept through upgrades |
| `remote.ssh` | Changed | `on` first lets an ssh server the installer made local-only listen for other computers again, now also where no firewall is active (it says that nothing then limits who connects); opens port 22 in every active firewalld zone and `off` closes only the zones it opened; for a server SD installed, `off` also makes it listen on this computer only again, so it works with no firewall; the report names a zone without the port; with no word it shows where the server listens and whose server it is |
| `run.in debug` | Changed | debugs the program in a separate session as the account's own Linux user (`sdrunin` with the account's group for a group account), with the account's switches in full |
| `run.in run` | Added | runs one program of an account as the account's own Linux user, in a separate session, on the administrator's screen; back in SDSYS when it ends |

## TOOLS

| Name | Change | What |
|---|---|---|
| `!tkconfirm` | Changed | its third argument (the name to type) is ignored and `res` is never `wrong`; a program's seven-argument call is unchanged |
| `tool.accounts` delete | Changed | a user account's dialog asks only whether its home directory is kept or removed, and Run; any other account gets the Run / Cancel box; no name is typed |
| `tool.ai`, `tool.backups`, `tool.bulk`, `tool.catalog`, `tool.dict`, `tool.entries`, `tool.files`, `tool.gates`, `tool.jobs`, `tool.menus`, `tool.query`, `tool.remote`, `tool.sessions`, `tool.voc` | Changed | the box that showed the command asks nothing more: no name, word or number is typed before it runs |
| `tool.bulk` undo file | Changed | `&bulk.undo&` is closed to other Linux users (in SDSYS to all but `sdsys`) each time a run or an undo opens it; it was readable by every local user |
| `tool.entries` undo file | Changed | `&entries.undo&`, which holds other accounts' records, is readable by `sdsys` only (also when `copy.to.account ... replace` writes it); it was readable by every local user |
| `tool.entries` `D` of a program | Changed | deletes its catalog entries too (local in the account's VOC, private, and global), naming each in the box; the audit line adds `catalog=`; a catalog entry was left before |
| `tool.entries` `T` | Added | copies the record under the cursor into another account picked from a list, through `copy.to.account`; Replace only when the target has it, and `U` puts the old one back |

## REMOVED

| Name | Change | What |
|---|---|---|
| Messages 11810 and 11813 | Removed | "nothing was run: what was typed is not ..." and "type ... to run it", which only the typed-name step used |
| The installer's "Restart Computer?" | Removed | the installer no longer offers to reboot; a new group needs only a fresh login, which it tells you about when needed |
| The typed-name step of the confirm box | Removed | the second box that asked for a name after Run; Run is the one step |
