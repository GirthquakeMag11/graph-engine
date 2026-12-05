<p align="center">
  <img src="docs/readme/hero.png" width="880" alt="New for your terminal: GRAPH ENGINE. Drive your projects. Don't get out and push. An engine for building and running graphs of AI agents. Be as hands-on as you like. It will never make you.">
</p>

<h3 align="center">Hand a project to AI agents and you soon have a second job:<br>keeping track of the first one.</h3>

<p align="center">
You check what each agent did. You catch what it forgot, restart what stalled,<br>
and carry the state of the whole thing in your head. The more you take on, the more of your day goes to pushing.
</p>

<p align="center">
graph-engine is built to take that second job off you. In its editor you lay your project out as a graph:
a node for each piece of work, with its own agent or script, and an edge for each hand-off.
The engine does each node's work when it arrives and routes it on. You watch it in the live view, and decide where it goes next.
</p>

<table>
<tr>
<td width="33%" valign="top">
<h4>YOU'RE THE DRIVER, NOT THE MECHANIC.</h4>
Lay out once who does what and where the work goes after it. Give any node its first piece of work and the graph carries it from node to node; send it to several nodes at once and they work side by side. Step in where you like: an interactive node lets you work with its agent and finish it yourself.
</td>
<td width="33%" valign="top">
<h4>THE ROAD GETS LONGER. THE WHEEL STAYS THE SAME SIZE.</h4>
Your requirements are held by the structure of the graph, not by a prompt a model may forget. The conditions on a node's edges test what it was given, what it said, what it did and how it ended, and decide where the work goes next. A failure is routed on like any other outcome. That is how the work is meant to grow without your attention growing with it.
</td>
<td width="33%" valign="top">
<h4>LIFT THE HOOD WHENEVER YOU LIKE.</h4>
Nothing runs out of sight. The live view shows the graph you built as the engine reports it: which node is working, what it was handed and where its work went. Change any node in the editor, and the graph works as changed.
</td>
</tr>
</table>

<p align="center"><sub>
graph-engine is in development, and what it is built to do is not yet all it does.<br>
It runs on Linux in a terminal; the chat's pictures need one with Kitty graphics, such as Ghostty. Models are reached through OpenRouter with your own key.
</sub></p>


## Install (Linux x86_64)

```sh
curl -fsSL https://github.com/GirthquakeMag11/graph-engine/releases/latest/download/install.sh | sh
```

It opens a panel in your terminal and asks one question. The question shows where graph-engine goes
(`~/.local/share/graph-engine/`), the `graph-engine` command it makes in `~/.local/bin`, and the one line it adds
to your shell's startup file if that folder is not on your `PATH`. It needs Linux on x86_64 with glibc 2.35 or newer
(Ubuntu 22.04, Debian 12 and later); a machine it cannot run on is told so before anything is downloaded.

**Start.** `cd` into a project directory and run `graph-engine`. The current directory is the project directory:
the program keeps its own `.graph-engine/` folder there, and its sessions are keyed to that directory.
`graph-engine --version` prints the installed version.

**Update.** When a newer release is out, graph-engine shows a short note at the top, such as
`0.1.1 Alpha available · /update`. Type `/update`: it shows what is new, asks once, installs it and reopens where
you were, in the same project and the same session.

**A named version.** To install a particular release, older or newer, give its number:

```sh
curl -fsSL https://github.com/GirthquakeMag11/graph-engine/releases/latest/download/install.sh | sh -s -- 0.1.0
```

**Uninstall.** `graph-engine --uninstall`, or the install line with `sh -s -- --uninstall`. It asks once, then
removes the program, its command and the `PATH` line it added. Your projects and saved sessions are kept.

**The key.** graph-engine reads the OpenRouter key from the `OPENROUTER_API_KEY` environment variable. It is
never stored: do not write it into a file in a repository (no `.env`).

- Ask for it each run: if `OPENROUTER_API_KEY` is not set and you start `graph-engine` from a terminal, it
  prompts for the key (hidden input) and keeps it only for that run.
- Or set it for one shell: `stty -echo; read -r OPENROUTER_API_KEY; stty echo; export OPENROUTER_API_KEY`
  (paste the key, press Enter), then start `graph-engine`.
- To replace the key, run that `read` line again with the new key (or `unset OPENROUTER_API_KEY` and start
  `graph-engine` so it asks). `graph-engine key-help` prints these instructions without needing a key.

The installer checks every download against the sha256 published with the same release. That shows the files
arrived whole; it does not show who made them.


graph-engine is built from a private development repository. This repository holds only its releases and this page.
