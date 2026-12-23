# Changelog

What changed in each version of Claude Companion. The app shows these notes after it updates, and
under Settings › Updates.

Versions up to 0.1.16 are the history of [cc-same](https://github.com/songkeys/cc-same) by
Songkeys, kept as written (so they say "CC Same"); Claude Companion forks from 0.1.12 and merged
0.1.13 to 0.1.16 afterwards.

## 0.4.0 - 2026-12-23

Brings in cc-same 0.1.15 and 0.1.16.

### Added

- **Account switching on Linux with Anthropic's Claude Desktop** (from cc-same 0.1.15). The window,
  the tray menu and `claude-companion switch` switch accounts there as they do on a Mac. Claude for
  Linux does not ask before it quits, so finish what it is working on first. Builds of Claude from
  other packagers are found by their `claude-desktop` launcher; that part is untested on a real one.

### Changed

- **Organizations of one login stay in step while Claude is open** (from cc-same 0.1.16). Claude
  shows one organization at a time. Before, every organization of the login counted as open and was
  caught up only once you switched accounts or quit Claude; now only the one Claude shows waits.
- **Removing an account leaves its sessions alone unless you ask.** The question has a box, *Also
  remove all of its sessions*, and it starts unticked: only the sign-in kept for the account is
  forgotten. Ticked, the sessions go to the trash for 30 days, the other accounts keep their copies,
  and you see how many sessions only this account has. On the command line `remove` does the same
  with `--delete-sessions`. cc-same 0.1.16 does it the other way round (sessions removed unless you
  say not to); here nothing is deleted without being asked. An account that Claude was never seen
  signed in to has only its sessions, so removing it removes them.

### Fixed

- **The background agent used the CPU with nothing to do** (from cc-same 0.1.15). It read the time of
  every session file every 2 seconds. It now goes by the times of the folders and looks less often
  while Claude is closed; the app looks less often while only its tray icon is there.
- **Windows: it went by an old Claude log.** Claude now writes its log to `%LOCALAPPDATA%\Claude\logs`
  and leaves the earlier one in its data folder; the newest log counts now.
- **Windows: background sync set up from inside Claude was gone after a restart.** What a Claude Code
  session in Claude Desktop sets to start at login stays inside Claude's own app package. `install`
  and `uninstall` now stop there and say where to run them instead.
- **Windows: a script that ran `install` could wait forever** for the background agent, which held on
  to the pipe the script reads from.
- **A state file that could not be read was replaced with an empty one.** It is left alone now,
  nothing is written, and the file is named.
- **A crash in the middle of an account switch could lose a sign-in.** Each step is noted before it
  is made, so an interrupted switch can be undone.
- **Switching accounts stopped Claude in the middle of its work.** Claude is now asked to quit the way
  the Dock does, so with work in progress it asks first and can finish before the switch.
- **Scheduled tasks could disappear from every account.** An account whose session folder had been
  deleted began with an empty task list when Claude signed in to it again, and that was taken for
  deleted tasks. Such an account starts over now, like a new one.
- **The last account showed as open while Claude waited for a sign-in.** It now has its Switch
  button.
- **The agent's usage-history thread now stops with the agent**, at once, instead of after up to
  five minutes.

## 0.3.1 - 2026-12-19

### Fixed

- **Memory use no longer keeps growing** (from cc-same 0.1.14). The app and the background agent kept every version of a session's record they had read, and Claude saves a session in use every few seconds: after a couple of weeks each held more than 1 GB. They now keep one version of each session, and one copy for the accounts whose copies are the same.

## 0.3.0 - 2026-12-18

### Added

- **Usage history.** Claude Desktop keeps its plan-usage readings for 30 days and Claude Code
  deletes old transcripts; Claude Companion now copies both into a local SQLite database
  (`usage-history.sqlite` in its state folder) and keeps them for as long as you choose (2 years by
  default, or forever). The chart icon in the title bar (and Settings › Tools › *Usage history*)
  opens graphs of every account side by side (5-hour and weekly plan use, daily peaks), tokens per
  day, by model and by folder, with a switch to stop collecting, how long to keep, CSV export and
  *Delete*. The background agent and the app collect it; on the command line it is
  `claude-companion history` (`collect`, `keep <days|forever>`, `export plan|tokens`, `on`, `off`,
  `clear`). Plan readings are attributed to accounts by organization; tokens come from the
  transcripts all accounts share, so they are totals. Nothing leaves the computer.
- **Seventeen more interface languages**, bringing the total to 27: Italian, Dutch, Polish,
  Turkish, Ukrainian, Swedish, Danish, Norwegian Bokmål, Finnish, Czech, Hungarian, Romanian, Greek,
  Indonesian, Vietnamese, Thai and Hindi. They are machine translations, so wording may be off;
  corrections are welcome (see `docs/translations.md`). Plural forms follow each language's rules,
  and the language list follows the system language, including Norwegian `no`/`nn`.
- Community files: a Code of Conduct (Contributor Covenant 2.1), a security policy, contributing
  and support guides, issue forms for bugs and ideas, and a pull request checklist.

### Fixed

Thanks to mosleyit, who found these problems and sent the first fixes (#15).

- **Sidebar group sync never touches a database Claude holds.** If Claude started between the
  check and the moment Local Storage was opened, the open failed on Claude's lock and the run "put
  the backup back" anyway, deleting the files of the live database under a running Claude. Now a
  run takes the database's lock itself and keeps it until it is done, the restore after a failed
  write included: the lock Claude takes (`LockFileEx` on Windows, an `fcntl` write lock on Linux and
  macOS), so a Claude that is running is refused it, and one that starts later finds it held. Claude
  is asked about once more after the lock is taken. Because the lock is ours throughout, a failed
  write is always undone from the backup.
- **A restore is finished or not started, never left half done.** The backup is copied in beside
  the database and a small note is written; the files are then renamed into place (`CURRENT` last)
  and the note deleted. A crash or a forced quit in between is finished by the next run, before it
  reads anything.
- **Group sync says why it waits.** A `claude.exe` that cannot be inspected (on Windows, one of
  another user or an elevated one) holds group sync off, as it may be Claude. It is no longer
  reported as "Claude is running": the message says whether it is in your own session (probably
  started as administrator), in another user's session, or could not be placed.
- **Backups are checked when they are made, and can be put back with a command.** `groups
  --backups` lists the copies of Local Storage kept from before a change, and `groups --restore
  NAME` puts one back (Claude closed), keeping what was there. The copy from before a failed group
  write is kept (it was deleted before) and the error names the command.
- Group sync opens Local Storage without an info log, so Claude's own `LOG` is no longer renamed
  to `LOG.old` and restarted by every run that writes.
- Group sync defers when Claude may be running, checks again once it has waited for its lock, and
  does not keep the copy of a run turned away before it opened anything, so deferrals cannot push
  real backups out of the five.
- On Windows, a Claude from the `AnthropicPBC.Claude` Store package is recognised as Claude
  Desktop when checking whether it runs.

### Changed

- **Plan use shows as soon as Claude writes it.** While the window is open, the app watches Claude's
  plan-usage record every 1.5 seconds instead of waiting for the 12-second refresh (from
  Arcaneology's cc-same pull request 9).
- The app carries only released changelog sections: `build.rs` leaves out `## Unreleased`, so notes
  there reach no build until they have a version number. A release warns if one is left behind.
- CI reports on every change and skips its long jobs when only documents, licence texts or GitHub's community files change; a final `CI result` check is the one `main` requires. CodeQL is a workflow (`.github/workflows/codeql.yml`: actions, Python and Rust, default queries, weekly) that skips the same changes.
  Editing `CHANGELOG.md` alone starts neither the build nor the scan.
- Contributing: a contribution made with an AI agent names it in its commit trailers (`Co-Authored-By:`), and sending a contribution also lets the maintainers offer it under MIT upstream, with credit (see `CONTRIBUTING.md`).

## 0.2.3 - 2026-11-22

### Added

- **Weekly reset countdown.** Claude keeps no reset time on disk, so you give it once: in the app, the
  pencil on an account (*Edit…*) takes a weekday and a time; on the command line,
  `claude-companion reset <account> <day> <time>` (or `--clear`; no account lists them). The account
  list then shows the time left (`3d 4h`) with the day and time on hover, and `accounts` adds
  `resets in 3d 4h` (and `weeklyReset` / `nextWeeklyReset` in `--json`). A weekly reading from before
  the last renewal counts as 0%. Taken from Arcaneology's cc-same pull request 9 (credited in NOTICE.md);
  nothing is read or sent, and accounts without one are unchanged.

### Fixed

- **The macOS build.** The 0.1.13 merge left forced quit using constants upstream had replaced, so
  the macOS app and command line did not compile and the 0.2.2 release was never published. This
  release is the first with the 0.1.13 changes built on macOS.

### Changed

- Dependencies: the Dependabot updates for clap, dirs 7, libc, reflink-copy, serde_json, uuid,
  windows-sys 0.61, sha2 0.11, tray-icon 0.26 and the rest of the weekly groups, with the code they
  needed. `rusty-leveldb` stays on 3.x (it writes Claude's sidebar-group database) until 4.x is tried
  against a real Claude.
- GitHub Actions run on Node 24: checkout 7, upload-artifact 7, download-artifact 8, action-gh-release 3.

## 0.2.2 - 2026-11-21

Tagged, but its macOS builds did not compile, so no release was published; the fix is in the next
version.

### Changed

- **Merged upstream cc-same 0.1.13.** Switching from the window or the menu bar now opens Claude
  even if it was closed (`claude-companion switch` still leaves a closed Claude closed), and the
  confirmation says so.

### Security

- **rustls 0.23.46** in the app (four Dependabot advisories: session Debug output exposing TLS
  secrets, Brotli certificate decompression memory, ECH rejection, and a key-exchange poisoning case).

### Fixed

- **macOS: switching accounts could stop at "Switching...".** Claude's crash reporter can keep
  running after Claude quits, and the switch waited for it. It now waits for Claude and its
  helpers only, waits for Claude's updater to finish, and opens Claude again if a switch fails
  after Claude quit. (From upstream 0.1.13; not testable on Windows, so unverified here.)

## 0.2.1 - 2026-11-20

### Changed

- **New icon and tray artwork** (two overlapping window outlines with a prompt chevron), replacing
  cc-same's rings, with the script that draws it all (`scripts/make-art.py`).
- Switching accounts was checked against copies of a real Windows setup, not only stand-in data:
  Claude Desktop's sign-in (63 files) went away on `add` and came back identical on `switch`, and
  Claude Code's sign-in switched back and forth with its credentials byte for byte the same.
  Nothing of the original was touched. Real Claude opening the results is still untested.

### Fixed

- **The minimum Rust version is 1.89**, not the 1.85 the manifest, README and CI claimed: a locked
  dependency (`uuid`) needs 1.89. Found by building on Linux in a container.
- Two tests failed on Linux (not the product): one relied on file times that Linux does not tell
  apart within a few milliseconds, the other on a read-only folder that root ignores. Both are
  fixed, and the engine and command-line tests now pass on Linux, as root and as a normal user.
- **Rewriting Claude Code's `.claude.json` no longer alters numbers.** The file holds long
  decimals (costs, timings); they used to come back one digit off in the last place after a
  switch, MCP share or settings change. Every JSON file this tool rewrites now keeps its numbers
  exactly (`float_roundtrip`).

## 0.2.0 - 2026-11-20

### Added

- **Switching accounts on Windows and Linux**, as on macOS: `claude-companion switch`, `add`,
  and the app's account list now work there too. The sign-in files are moved as they are, never
  read or decrypted. Windows also keeps the sign-in's cookies in `Network`, which is handled, and
  Claude is started again from its Store package or its installer build, whichever holds the
  data in use. How Claude's sign-in is laid out on Windows and Linux follows the research in
  [claude-switcher](https://github.com/nyxon-tech/claude-switcher) by NeezerGu and Nyxon.
- **Quitting Claude on Windows.** Windows keeps Claude running in the tray when its window
  closes, and nothing from outside quits it politely. The app says so and offers **End Claude**;
  on the command line, `switch --force` and `add --force` do the same after a few seconds.
  Linux sends the quit request (SIGTERM) to the app, as macOS does.

- **Lost chats, copying and export** (`claude-companion chats …`), after
  [claude-switcher](https://github.com/nyxon-tech/claude-switcher):
  - `chats list` shows every chat of every account; `chats lost` finds conversations whose
    history is on disk but that no account's list shows, and `chats rescue --to <account>` gives
    them a card again so Claude shows them (your other accounts get them through sync).
  - `chats copy --from <a> --to <b>` puts one chat, or all of them, into another account's list
    (the newer card wins, deleted chats stay deleted): for accounts you keep out of sync.
    There is no *move*: a deleted card travels to every account that syncs, so a move would
    delete the chat everywhere.
  - `chats export <id> [--format md|html]` writes a chat as Markdown or a self-contained page.
  - Every write goes through the same engine as sync: never into a list Claude has open, only
    after a snapshot (`restore <id>` undoes it), and never over a newer card.
- **Token statistics** (`claude-companion stats`): tokens by model, day and folder, counted once
  per reply from Claude Code's local transcripts. Nothing is sent anywhere.

- **The same in the app.** Settings has a new **Tools** group: *Lost chats* (find them, then
  rescue them after a confirmation), *Export a chat* (Markdown or a web page, into Downloads),
  *Token statistics*, *Diagnostics* (what `doctor` prints) and how long Claude Code keeps other
  transcripts (`retention <days>`). The account list has arrows to reorder accounts (`move`).
  With these, nothing the command line does is missing from the app, and the command line has
  `doctor` and `plan` for what the window shows as its headline. The app's new rows were checked by
  building, linting and unit tests, not yet by eye on every system.

- **One set of sidebar groups for every account** (`claude-companion groups`, off until you turn
  it on with `config --groups on` or Settings › Sync; Settings › Tools has *Preview* and *Merge
  now*). Claude keeps each account's custom groups in its Local Storage; this merges them three
  ways against the last result, so a group made, renamed, reordered or deleted in one account
  reaches the others, and a deleted group does not come back. Ported from the group merge in
  [claude-desktop-session-sync](https://github.com/RasmusKD/claude-desktop-session-sync) by
  RasmusKD, which also taught the order of things: groups live on claude.ai for each account, so
  the merge marks the account Claude starts on as the one to push, and the others pick the groups
  up when you switch. Only while Claude is closed; Local Storage and Claude's config file are
  backed up first, and the write is checked and rolled back if it does not read back. Tested
  against stand-in databases, not yet against a real Claude profile.

- **Control Claude Desktop and Claude Code from one place.**
  - `claude-companion code status | sessions | resume | run | settings`: find Claude Code
    (`CLAUDE_COMPANION_CLAUDE` overrides, Claude Desktop's own `claude.exe` is never mistaken for
    it), see who it is signed in as, list its terminal sessions, continue one in the folder it
    worked in (in this terminal or `--new-window`: Windows Terminal or a console on Windows,
    Terminal on macOS, the first known terminal on Linux), and read or change its user settings
    by dotted name. Shown settings hide secrets; a change keeps the previous file beside it.
  - `claude-companion mcp list | share`: the MCP servers of Claude Desktop
    (`claude_desktop_config.json`) and Claude Code (user scope in `~/.claude.json`) side by side,
    and a copy of what one lacks into the other. Servers that differ are kept unless you pick a
    side with `--to` and `--overwrite`; remote servers do not go into Desktop; Desktop's file is
    only written while Desktop is closed; backups and a read-back check as for groups.
  - `claude-companion open desktop | code [dir]` and `quit`; `doctor` now reports on Claude Code too.
  - In the app, Settings › Tools has *Claude Desktop* (open), *Claude Code (terminal)* (a new
    terminal, or continue a recent session) and *Share MCP servers* (preview, share).
  - `claude-companion code login save | list | use | forget`: switch the account **Claude Code**
    is signed in to (Windows and Linux; the app has *Claude Code sign-in* in Settings › Tools).
    A saved sign-in is a byte-for-byte copy of `.credentials.json` plus the `oauthAccount` entry of
    `.claude.json`, kept in Claude Companion's private state folder and never read or printed.
    Switching saves the current sign-in first (so refreshed tokens are kept), checks the result
    reads back and puts both files back if it does not. `CLAUDE_CONFIG_DIR` is honoured. Not on
    macOS, where the sign-in is in the Keychain. Tested with stand-in files only, never against a
    real Claude Code sign-in; close running Claude Code sessions before switching.
  - **App and command line match.** Settings › Tools gained what it lacked: *All chats* (show,
    and copy one account's chats into another's), *Terminal sessions*, *Claude Code settings*
    (show, and the permission mode), *Show servers* for MCP, *Quit…* for Claude Desktop, *New in
    folder…* and *Forget…* for Claude Code. What stays on one side only is listed in the README.
  - Opening terminal windows is untested on macOS and Linux.

- **Contact and support.** `claude-companion about` (and Settings › About and support in the
  app) shows the version and licence, a SimpleX contact link for the developer, the Ko-fi page and
  crypto donation addresses (buttons copy each address; the Bitcoin one is a Silent Payments
  address). It only shows them: nothing is sent anywhere. A `.github/FUNDING.yml` adds a Sponsor
  button on GitHub.

> Switching on Windows and Linux is tested against stand-in data and compiles on all three
> systems, but it has not yet been run against a real Claude Desktop there. Treat it as a
> first release of that feature, and report what you find.

### Changed

- **Claude Companion.** This is a hard fork of cc-same 0.1.12, renamed to Claude Companion. The
  command is `claude-companion`, settings and state live in a `claude-companion` folder, the
  environment variables start with `CLAUDE_COMPANION_`, and updates come from this project's
  releases. It runs alongside a cc-same install without sharing its state, but run only one of
  the two background agents.
- **New license: AGPL-3.0-or-later.** The inherited code stays available under its original MIT
  terms upstream; its notices are kept in `LICENSES/`, and `NOTICE.md` credits every project this
  one builds on.

## 0.1.16 - 2026-12-23

### Changed

- **Organizations of one login stay in step while Claude is open.** Claude shows one organization at
  a time, but CC Same took every organization of the login for open, and caught them up only once you
  switched accounts or quit Claude. Now only the one Claude shows waits.
- **Removing an account can remove its sessions, too.** The question before it has a box for that,
  ticked at first. The sessions go to CC Same's trash for 30 days, the other accounts keep their
  copies, and you see how many sessions only this account has. Untick it to only forget the
  sign-in. Accounts that Claude was never seen signed in to can be removed as well. On the command
  line: `cc-same remove`, with `--keep-sessions` to leave them.

### Fixed

- **Scheduled tasks could disappear from every account.** When an account's session folder had been
  deleted and Claude signed in to it again, it began with an empty task list, and CC Same took that
  for deleted tasks. Such an account starts over now, like a new one.
- **The last account showed as open while Claude waited for a sign-in.** After Sign In to Another
  Account…, its row still said "Open in Claude". Now it has its Switch button.

## 0.1.15 - 2026-12-23

### Added

- **Account switching on Linux.** With Anthropic's Claude Desktop for Linux, the window, the tray
  menu and `cc-same switch` now switch accounts as they do on a Mac. Claude for Linux doesn't ask
  before it quits, so finish what it is working on first.

### Fixed

- **The background agent used the CPU with nothing to do.** It read the time of every session file
  every 2 seconds and compared all of them once a minute: up to 6% of a core on a Mac and 28% on a
  Windows PC, more with more sessions. It now goes by the times of the folders, and looks less often
  while Claude is closed: under 1% in the same tests. The app looks less often, too, while only its
  tray icon is there.
- **Windows: CC Same went by an old Claude log.** Claude now writes its log to
  `%LOCALAPPDATA%\Claude\logs` and leaves the earlier one in its data folder. CC Same still read
  that one, so it could take an account from months ago for the one Claude has open, and leave that
  account's copies behind for as long as Claude ran. It goes by the newest log now.
- **Windows: background sync set up from inside Claude was gone after a restart.** What a Claude
  Code session in Claude Desktop sets to start at login stays inside Claude's own app package.
  `cc-same install` said that background sync was on, and Windows never started it again. `install`
  and `uninstall` now stop there and say where to run them instead.
- **Windows: a script that ran `cc-same install` could wait forever.** The background agent held on
  to the pipe the script reads the output from, for as long as it ran. It no longer gets that pipe.
- **A state file that could not be read was replaced with an empty one.** CC Same then no longer
  knew what it had synced. It leaves the file alone now, writes nothing, and names the file.
- **A crash in the middle of an account switch could lose a sign-in.** Each step is now noted
  before it is made, so an interrupted switch can be undone.
- **Switching accounts stopped Claude in the middle of its work.** Since about November Claude no
  longer asks when it is told to quit the way CC Same did. CC Same now asks it the way the Dock
  does, so with work in progress Claude asks first again, and can finish before the switch.
- **Security fixes** in the TLS library the app checks for updates with (rustls 0.23.46).

## 0.1.14 - 2026-11-23

### Fixed

- **Memory use kept growing.** The app and the background agent kept every version of a
  session's record they had read, and Claude saves a session in use every few seconds: after a
  couple of weeks each of them held more than 1 GB. They now keep one version of each session,
  and one copy for the accounts whose copies are the same.

## 0.1.13 - 2026-11-03

### Changed

- **Switching opens Claude.** Switching from the window or the menu bar restarted Claude only when
  it was open: with Claude closed, it changed the sign-in and left Claude closed. Now Claude opens
  on the new account either way. `cc-same switch` still leaves a closed Claude closed.

### Fixed

- **macOS: switching accounts could stop at "Switching…".** CC Same waited for every program in
  Claude's app to exit, and Claude's crash reporter can keep running after Claude quits. Claude
  closed, nothing happened for a minute, then the switch gave up and left Claude closed. CC Same
  now waits for Claude and its helpers only, and a switch that fails after Claude quit opens
  Claude again. Claude's updater went unnoticed too; a switch now waits for an update to finish
  before touching Claude's files.

## 0.1.12 - 2026-10-28

### Changed

- **macOS: the Dock icon goes with the window.** CC Same used to stay in the Dock for as long as
  it ran, even when all you used was its menu bar icon. Now it's in the Dock while its window is
  open and leaves when you close it, and at login it starts in the menu bar alone. To keep it in
  the Dock, turn on **Always show in the Dock** in Settings.

## 0.1.11 - 2026-10-27

### Fixed

- **SSH sessions could reconnect to another account's Claude.** A Code session over SSH leaves
  Claude running on the host, signed in to the account that started it. CC Same copied the link
  to that process along with the session, so after a switch another account could pick it up
  and use the first account's plan. Each account now keeps its own; the conversation still
  carries over, and the other account starts a process of its own on the host.
- **Windows: no sessions with Claude Desktop 3 from the Store.** Desktop 3 moves a Store build's
  data to `%LOCALAPPDATA%\Claude-Data`, where CC Same didn't look, so it found no sessions and
  stopped syncing. It looks there now, and in the older folder of either of Desktop's Store
  packages.
- **Windows: the Settings button didn't open Settings.** Windows took a click on it for the start
  of dragging the window, so only Ctrl+, worked.

## 0.1.10 - 2026-10-05

### Added

- **Name an account**: point at it in the window and click the pencil beside its name (or
  right-click it and choose **Name…**). The list then shows that name instead of the email, or
  instead of the ID of an account whose email CC Same can't find; a name given with
  `cc-same alias` now shows the same way, rather than in a tag beside the email. Names can use
  letters of any script, like 工作 (up to 24 characters), and the command line takes them too.

### Removed

- **Cowork sync.** From October 6, 2026, new Cowork tasks on Pro and Max plans run in the cloud,
  where each account keeps its own and CC Same can't reach them, so the experimental option is
  gone from Settings and from `cc-same config`. Cowork sessions copied earlier stay where they are,
  and Code sessions sync as before.

### Fixed

- **Plan usage could look up to date when it wasn't.** Claude checks an account's plan every 15
  minutes while it runs, but since Desktop 2.19675 Anthropic can pause those checks until Claude's
  menu in the menu bar (or system tray) has been opened in the last day, so a reading could be a
  day old. A reading older than half an hour now shows its age, in the window and in the menu bar.
  For the account Claude is signed in to, a 5-hour reading that old shows as unknown, and pointing
  at it tells you how to have Claude check again.

## 0.1.9 - 2026-10-01

### Changed

- **Your accounts are a numbered list, the way claude-swap keeps them.** An account joins by
  itself the first time Claude signs in to it, and keeps its number. In the menu bar, Switch
  Account starts with **Next Account**, which goes round the list; an account's menu in the window
  (right-click) leaves it out of that, or removes it from the list. The command line follows
  claude-swap too: `cc-same switch` goes to the next account, `cc-same switch 2` or
  `cc-same switch work` to one (aliases come from `cc-same alias`), and `--strategy best` to the
  one with the most of its plan left; `add`, `remove`, `disable`, `enable`, `move` and
  `accounts --json` are new. `sign-in` and `forget` still work.

### Added

- **Plan usage beside each account**: the 5-hour and weekly windows, as Claude last read them.
  CC Same reads them from Claude's own record and asks Anthropic nothing, so an account's numbers
  are as fresh as the last time Claude used it.

### Fixed

- **A switch could hang on “Restarting Claude…”.** When Claude has work in progress, it asks
  before it quits (“Claude is still working”). Choosing Cancel there left CC Same waiting for a
  minute, and choosing Wait for Claude made it give up while Claude went on to quit later, still
  signed in to the same account and not reopened. CC Same now follows the answer: while Claude
  asks, it says so and offers **Stop Waiting**; when the answer is to wait, it waits for the work
  to finish and then switches.

## 0.1.8 - 2026-10-01

### Fixed

- **A cleared conversation could come back.** If you cleared a conversation and didn't write in
  it again, say you cleared it and then archived it, CC Same mistook the cleared session for a
  damaged one and kept the copy from before the clear. Your other accounts kept the old
  conversation, the window said an update would land when you switch accounts or quit Claude, and
  that update gave the account you had cleared it in the old conversation back too, unarchived if
  you had archived it. A cleared conversation now reaches every account like any other change.

## 0.1.7 - 2026-09-30

### Fixed

- **Switch Account was missing from the menu bar.** The menu is built when the app starts, before
  it has read your accounts, and it added Switch Account only if it already knew then that switching
  works here, so it never did. On macOS it is now always there; the accounts fill in once they are
  read.

## 0.1.6 - 2026-09-30

### Changed

- **Switch Account in the menu bar lists every account, and asks first.** It used to list only the
  accounts CC Same had kept a sign-in for, so until your first switch it showed just the account in
  use. Now every account is there. Choosing one asks before Claude restarts, since a menu item is
  easy to hit by mistake; an account whose sign-in isn't kept yet offers to sign in to it instead.

## 0.1.5 - 2026-09-30

### Fixed

- **An account showed up once per organization**, the same email on two rows, and every row said
  “Open in Claude”. Claude keeps a session list for each organization an account is used in, and
  signing in to one account after another can leave an empty list in the other account’s
  organization. The window now shows each account once, reporting the list Claude shows for it,
  and marks only the account Claude is signed in to as open. CC Same still keeps every list the
  same. `cc-same doctor` also names only that account as open.
- **Updates to an account could wait until Claude restarted** when Claude had been open for a few
  days. CC Same read only the end of Claude’s log to see which account is in use, and could fall
  back to an older log’s line about another account. It now reads the whole log.

## 0.1.4 - 2026-09-30

### Fixed

- **Background sync stopped after updating** on macOS, with “launchctl bootstrap failed: 5:
  Input/output error”. After an update the app restarts the background agent: it now restarts it
  in place, waits for launchd to let go of the old one when it has to load it again, and retries.
  An agent that is switched on but not loaded is set up again by itself when the app opens, and a
  failure there no longer shows an error: the background switch says how it stands.

## 0.1.3 - 2026-09-29

### New

- **Switch accounts in one click** (macOS). Each account in the window has **Switch**, and the menu
  bar has **Switch Account**: Claude restarts signed in to the other account, without signing out
  of either. CC Same keeps each account’s sign-in on this Mac, as Claude stored it, and trades them
  while Claude restarts. To add an account, **Sign in** (or **+**) restarts Claude on its sign-in
  page; the account you were using stays one click away. On the command line: `cc-same accounts`,
  `cc-same switch`, `cc-same sign-in` and `cc-same forget`.

### Fixed

- **Check for Updates… in the app menu opened a second window.** It now brings the one window
  forward.
- **Messages shown while Settings is open** were pushed off the left edge of the window. They now
  appear centered at the bottom, over the settings.

## 0.1.2 - 2026-09-29

### Fixed

- **Background sync on macOS never started.** The switch stayed at “starting…” and then said “On,
  but not running”. The app set the agent up as a copy of its own program, and macOS refuses to run
  that program outside the app. The agent now runs the app’s program where it is, and an agent set
  up by 0.1.0 or 0.1.1 is set up again the next time the app opens. Run from a disk image, the app
  first asks to be moved to the Applications folder.
- **System Settings lists the background item as CC Same**, with its icon. 0.1.1 meant to, but
  the copy stood in the way.

## 0.1.1 - 2026-09-29

### New

- **Updates inside the app.** CC Same looks for a new version on GitHub once a day, downloads it in
  the background, checks it, and installs it when its window is closed or it quits. **Update** in
  the window installs it right away. Settings › Updates turns either off and shows what changed in
  each version.
- **Check for Updates…** in the menu bar / tray menu and in the app menu.

### Fixed

- **No false alarm about transcripts.** Since Claude Code 2.1.248, the transcripts of Claude Desktop
  sessions are kept at any age unless a setting limits them. CC Same now reads the settings that
  apply (yours, your organization’s, and which Claude Code you have) and warns only when a
  transcript would really be deleted. **Keep them** can be undone from Settings, and
  `cc-same retention` explains the same, with `--keep` and `--undo`.
- **“On, but not running” right after switching on.** The background switch now says the agent is
  starting, and the agent checks in every 15 seconds, even during a long sync.
- **The background item in System Settings** is listed as CC Same, with its icon, instead of under
  the name on the developer’s certificate. The background agent is updated along with the app.

## 0.1.0 - 2026-09-29

The first release: keep Claude Desktop’s local sessions identical across all your accounts. Sign
out, sign in with another account, and everything is still there.

- Every account's local Code sessions stay in step: titles, archive state, deletions, scheduled
  tasks and task suggestions. Local Cowork sessions are optional (experimental).
- The index Claude Desktop has loaded is never touched. CC Same mirrors it to the other accounts,
  and catches up the one you left after you switch accounts or quit.
- Snapshots before the first change and at most hourly afterwards, restorable from Settings or with
  `cc-same restore`. Anything removed or replaced goes to a trash folder for 30 days.
- A small app with a menu bar / tray icon and an optional quiet start at login, in light and dark,
  and in 10 languages.
- A command-line tool on the same engine: `doctor`, `plan`, `sync`, `install`, `restore` and more.
