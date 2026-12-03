Title: run.in
Subtitle: The administrator's account-scoped run: one command from a fixed list, inside a registered account, and always back in SDSYS.

This page continues [The Master Files: Global
Changes](19a-the-master-files-global-change.html).

## Running one command inside an account: `run.in`

A program is compiled, cataloged and debugged in its own account: its VOC, its private catalog,
the files its I-types translate through. An account that is locked out of its own programs
(`bp-off`) cannot do any of that, so the administrator does it for the account.

```
run.in acme basic bp prog
run.in acme basic bp prog debugging no.query
run.in acme catalog bp prog local no.query
run.in acme decatalog prog
run.in acme delete.catalog prog local
run.in acme debug bp prog
run.in acme run bp prog
run.in acme compile.dict cust total
```

The verb is in the SDSYS VOC only and refuses anyone else ("Command requires administrator
privileges"). It runs **one** command from the list above, in a **registered** account (never
SDSYS itself, never a path), and **it is back in SDSYS when the command ends**. That includes a
command that aborts, a break and a run-time error in a program being debugged: the session is put
back before anything else happens and says so ("run.in: the command did not finish; the session is
back in account acme"). Without this an administrator would be left in the account, with the
command's reach, until typing `logto sdsys` (the administrator's way back by hand; it is refused to
every other session).

What it checks before it changes anything: the account, and the one name of `decatalog` and
`delete.catalog`, are one plain word (a-z, 0-9, dot, dash and underscore, a letter or digit first, at
most 64 characters, and not a word SD reads as an option); a file or program name is a record id that
must exist in the account (below); each option is on that command's own list and is given once; the first name of
`basic`, `catalog`, `debug` and `compile.dict` is a file in **that account's** VOC. **The command
SD runs is built from those words and is never the text you typed.** **`basic` is always given
`no.catalog`**, so a `$catalog` directive in the account's source (or in a file it includes, or in
its `$BASIC.OPTIONS`) is not acted on: without it, compiling the source as the administrator would
catalog it as the administrator, in the global catalog if the directive says `global`. To
catalog a program of an account, say so: `run.in acme catalog bp prog`. For these commands `run.in`
does not start the account's `login` paragraph (it would run with the administrator's rights), and it
does not nest. `run` and `debug` are different: their session is the account's own (below).

**File and program names may be in any case.** For `basic`, `catalog`, `debug`, `run` and
`compile.dict`, the file and the program (or item) must exist in the account. Each is looked up as
typed, then in lower case, then in upper case, so `run.in acme basic BP MAINPROG` compiles a QM
program kept under its upper-case name. A name with a space, a quote or a control character is
refused, and so is a missing one: *run.in: MAINPROG is not in BP in account acme; nothing was run*.

## `run` and `debug`: the program runs as the account

`run.in acme run bp prog` runs one program of the account, and `run.in acme debug bp prog` debugs
it. Neither runs in your session. SD starts the program in **a separate SD session whose Linux
identity is the account's**:

- for a **user** account, the account's own Linux user;
- for a **group** account, the system user `sdrunin`, holding only that account's group. The
  installer makes `sdrunin`; nobody can sign in as it.

In that session the account's own switches apply in full, `sh` and `os.execute` included. Its
edit gates are the account's, and it has none of the administrator's rights. The session starts as
the account's users' sessions do: `master.login` and the account's `login` paragraph run first. This is how you test a
program as its users run it, including one that runs operating system commands. The program uses
your screen and keyboard, and you are back in SDSYS when it ends. If it ends with a non-zero
status, run.in says so: *run.in: the program in account acme ended with status 1*.

**Breakpoints from the IDE go with it.** When you debug another account's program from the IDE
(F7 on a program opened from `tool.entries`), the lines you marked in the editor's gutter are
handed to the debugger in that session, and the lines still marked when it ends come back to the
tab, as they do for a program of your own.

The account's own sign-on rules still apply. A suspended account is refused, as it is to its users.
The audit trail records `run.in begin account=acme command=run bp prog as=account` and
`run.in end account=acme as=account status=0`.

## `basic`, `catalog`, `decatalog`, `delete.catalog` and `compile.dict`

**The command does not run as the administrator.** The account's files,
VOC and programs are written by the account's user, so nothing in them is trusted:

- **The words must be SD's own.** The command word and every option word must be, in that account's
  VOC, exactly the entry SD ships. An account that has changed or removed one (its own `basic`, say)
  is refused before anything happens: *run.in: basic is not SD's own entry in the VOC of account
  acme (it is missing or was changed there); nothing was run*. Put SD's own entry back in that
  account's VOC (the record of the same name in `newvoc`; `update.accounts` puts the shipped entry
  back, whether it is missing or was changed: it asks first only when the type differs, and it
  keeps an entry marked `[LOCKED]` unless it is a verb) and try again.
- **For the command itself the session is not the administrator.** Only the one gate the command
  needs is on (`bp-edit` for `basic`, `catalog`, `decatalog` and `delete.catalog`, `dict-edit` for
  `compile.dict`, none for `debug`), and `sh` and `os.execute` are off whatever the account's own
  switches say. A program being debugged therefore has the account's reach, not yours: it cannot
  open another account's files, run a shell command, `logto` another account (*logto is refused
  while run.in is running a command in account acme*) or follow a Q-pointer out of the account.
  Everything is put back when the command ends, as above.
- **Compiling reads the account and nothing else.** A `$execute` in the source is a compile error
  (*$execute is refused in a compile started by run.in*), and an include or a dictionary that lies
  outside the account is refused; SD's own `syscom` headers are still found.
- **Nothing is written outside the account, and no trigger of the account's runs.** The command
  itself runs as the `sdsys` user, which may write anywhere under the accounts root, so `run.in`
  looks first at every file the command would write or delete: the named file, its dictionary, its
  `.out` file, the private catalog a `$private.catalogue` record names, the object file a
  `decatalog` would remove. If one of them lies outside the account's own directory (links and
  `..` followed) the command is refused: *run.in: bp.out in account acme names a path outside the
  account; nothing was run*. A trigger is code the account's user wrote, and it would run on the
  command's reads and writes, so a trigger on the account's VOC or on any of those files is
  refused the same way: *run.in: voc in account acme has a trigger; nothing was run*. Edit such a
  file in the account it lives in, or take the trigger off first.

**What `basic` and `catalog` make belongs to the account.** The compiled program in the `.out`
file, and a private catalog entry, are given to the account when the command ends:

- in a user account, their owner becomes the account's user;
- in a group account, the owner stays `sdsys`, and the account's group can read and write them.

So the account's users can compile the program again themselves when they have `bp-edit`.

It adds no authority: the administrator can already `logto` into any registered account. What it
adds is the way back and a shorter list. Every use writes `run.in begin account=… command=…` and
`run.in end account=…` (or `run.in revert account=… reason=abort`) to the audit trail, and a
refusal writes `run.in refused …` with the reason.

## Continued in

[The Master Files: The Group and the
Modes](19c-the-master-files-group-and-modes.html) — the sdsys group and the
modes of what SD makes.
