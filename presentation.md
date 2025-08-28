---
marp: true
size: 16:9
paginate: true
header: 'Claude Code'
title: Claude Code for Geniuses
style: |
  header,
  footer {
    color: #666;
    font-size: 20px;
  }
  section {
    font-size: 25px;
  }
  section.table {
    font-size: 15px;
  }
  section.table thead, td{
    color: #0c0e12;
  }
  section.logo pre {
    border: 0;
    color: #ff9400;
    background-color: #181a1b;
    font-size: 30px;
    font-family: "Fira Code",monospace;
  }
---

<!-- color: #d9d6d0 -->
<!-- backgroundColor: #181a1b -->
<!-- _class: logo -->
<!-- _paginate: false -->

```text
 ██████╗██╗      █████╗ ██╗   ██╗██████╗ ███████╗
██╔════╝██║     ██╔══██╗██║   ██║██╔══██╗██╔════╝
██║     ██║     ███████║██║   ██║██║  ██║█████╗
██║     ██║     ██╔══██║██║   ██║██║  ██║██╔══╝
╚██████╗███████╗██║  ██║╚██████╔╝██████╔╝███████╗
 ╚═════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚══════╝

 ██████╗ ██████╗ ██████╗ ███████╗
██╔════╝██╔═══██╗██╔══██╗██╔════╝
██║     ██║   ██║██║  ██║█████╗
██║     ██║   ██║██║  ██║██╔══╝
╚██████╗╚██████╔╝██████╔╝███████╗ ██╗ ██╗ ██╗
 ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝ ╚═╝ ╚═╝ ╚═╝
```

...for geniuses

<!--
the talk is meant as an elevator pitch/summary/demo, you'll get the most out of it by exploring the slide deck (and following the links) after the presentation.
-->
___

## intro

- A comment from Reddit user Traditional_Pair3292 6 months ago put it quite well

> Yeah my experience with Claude has been similar. Other AIs are, at best,
> taking wild guesses at the correct answer. I always need to make significant
> changes to the code or throw it out entirely. With Claude, the code it
> generates always just works.

- Claude Code (***CC*** from here; too much typing :sweat_smile:) is like a
  junior SWE pair-programmer

<!--
the comment below is specifically about Claude *the model*, but IMO applies to CC as well

Maybe not so much "always just works"... but very high-quality
-->
___

## Claude Code

![w:1000](assets/deep_agent_arch.png)

- it's a CLI/REPL which is an *agent*, colloquially, a
["deep"](https://blog.langchain.com/deep-agents)
agent and not necessarily one which is focused on any specific domain

<!--
- NOT an LLM
- has tons of prompting/context embedded in it
- coding agent
-->
___

- ***CC*** is **very** easy to prompt
- I primarily use it in REPL mode inside of VS Code, but it can also be invoked
  as a command, e.g. `cat logs.txt | claude -p "explain"`
  ([Njengah/claude-code-cheat-sheet](https://github.com/Njengah/claude-code-cheat-sheet)
  is a great resource for CLI use)
- shows thinking, but not *full CoT*; **much** less verbose than other models
- fantastic docs
- **lots** of easy customization written in Plain English Markdown (PEM), or
  Python hooks for more complex tasks
- Claude models are superb;
  [system prompt](https://github.com/kn1026/cc/blob/main/claudecode.md) is superb
- ***CC*** uses "CLAUDE.md" files to intelligently detect your project type
  and automatically configure appropriate MCP servers
- uses a **much** more professional tone
  [(compare)](https://redhat-internal.slack.com/archives/C049QTKQ12R/p1755095330452799)

<!--
These are some CC highlights, also an implicit compare/contrast with other agents to other tools

- mention how customizable, PEM
-->
___

## a short sidebar

I think it's important to stop and note here that it's not just a "chatbot in a terminal"

- ***CC*** *integrates* with Code-alikes/JetBrains products (and "any IDE that
  has a terminal", though I've only tried Code/Cursor)

which means (among other things) that ***CC*** can e.g. read the results of
linters and so forth running against editor tabs, and react to them without
being explicitly prompted to
___

## quick starting gotchas

- manual installation isn't difficult, but...
- ...there are resources (install scripts, copr repo) in Slack channel
  <text style="color:#ee0000;">*#help-rh-code-assist*</text>
- if you're running Cursor (or Code/Void/any) from an AppImage, ***CC*** won't
  be able to install its extension automatically unless you provide a command in
  `$PATH` named e.g. `code` (I symlinked to the AppImage)

<!--
explicitly mention slack channel
-->
___

## tl;dr

- `/init` command to create a base "CLAUDE.md" ("memory") file for your repo (or
  an entire directory of repos!)
- memory files generally (others you create can be included into CLAUDE.md)
  (somewhat similar to Cursor's rules)
- big context, cleverly supplemented by note-taking in the local filesystem
  (more later)
- auto compact (summarize the current context), with manual `/compact` available
- custom slash commands and sub-agents :tada:

<!--
- some good habits
- good-to-know things
-->
___

## a quick demo

`/init` in action

<!--
demo "/init"

- point out reading cursorrules/copilot during `/init`
-->
___

## key points about the configuration system

**note**: natural language > configuration: describe intent rather than
configure behavior. this isn't like configuring a CLI tool using TOML.

- "memory" files (e.g. `$HOME/.claude/CLAUDE.md` and other places): contain
  instructions and context that Claude loads at startup. ***CC*** allows includes,
  e.g. `- @~/.claude/stonebld-local.md`
- slash commands (`$HOME/.claude/commands`): custom commands that can be invoked
  during a session with `/command-name`
- precedence/merging: higher-level configurations (Enterprise) override and
  merge with lower-level ones (User/Project)
- MCP servers: extend ***CC*** with additional tools and integrations
- settings files (JSON): configure permissions, config variables, and tool behavior

<!--
- mention memory files
- don't belabor this, it's more for reference.
- seeing lots of prompting anti-patterns in "rules" files
-->
___

## default tools available to Claude

<!-- _class: table -->

| Tool         | Description                                          | Permission Required |
|--------------|------------------------------------------------------|---------------------|
| Bash         | Executes shell commands in your environment          | Yes                 |
| Edit         | Makes targeted edits to specific files               | Yes                 |
| Glob         | Finds files based on pattern matching                | No                  |
| Grep         | Searches for patterns in file contents               | No                  |
| LS           | Lists files and directories                          | No                  |
| MultiEdit    | Performs multiple edits on a single file atomically  | Yes                 |
| NotebookEdit | Modifies Jupyter notebook cells                      | Yes                 |
| NotebookRead | Reads and displays Jupyter notebook contents         | No                  |
| Read         | Reads the contents of files                          | No                  |
| Task         | Runs a sub-agent to handle complex, multi-step tasks | No                  |
| TodoWrite    | Creates and manages structured task lists            | No                  |
| WebFetch     | Fetches content from a specified URL                 | Yes                 |
| WebSearch    | Performs web searches with domain filtering          | Yes                 |
| Write        | Creates or overwrites files                          | Yes                 |

you can run custom commands before or after any tool executes, using "hooks".
they're written in Python :tada:

<!--
just mention for reference
-->
___

## a quick demo session

leveraging ***CC*** for *really* mundane tasks (Stupid Pet Tricks)

<!--
demo merging 'delta_config' changes into .gitconfig

Please add the entries from the "delta_config" editor into @HOME/Source/c-c-presentation/.gitconfig, merging duplicate headers
-->
___

## customization

### slash commands (and another demo :roll_eyes:)

these are also written in PEM, and are stored in `$HOME/.claude/commands`. I'd
like to show you one I found which is quite handy.

<!--
I'd like to circle back to configuration, and show custom slash commands
-->

<!--
- show fix-github-issue.md
- more-or-less like a bash script
- *not* HOW, rather WHAT
-->
<!-- demo fix-github-issue 486 -->

___

### subagents

these are also written in PEM; they live in `$HOME/.claude/agents`. they're used
when you have task-specific workflows and/or need improved context management.

they're somewhere between a slash command and a full-fledged tool, or MCP
server. to give you a sense of what I mean, this is how they're invoked

`Use the code-reviewer subagent to check my recent changes`

<!--
- so contrasting with slash-commands, this is more like a "character prompt"
- "you're a senior code review specialist" etc.
- no steps or checklists here, it's all about setting context. there's very little difference between this and contributing guidelines for humans
- a quick note that the front-matter doesn't have some kind of schema of magic words: CC "understands" the concepts of *front-matter* and *metadata*, so, again, it's more about providing context
-->

<!--
output styles

- default (SWE)
- Explanatory
- Tutor
-->
___

## parting notes

- [a beginner's deep-dive](https://www.nibzard.com/claude-code/). wish I'd found
  this sooner.
- [troubleshooting tips](https://www.letanure.dev/blog/2025-08-09--claude-code-part-11-troubleshooting-recovery). good stuff
- [excellent, short list of tips(only 5!)](https://blog.whiteprompt.com/the-claude-code-playbook-5-tips-worth-1000s-in-productivity-22489d67dd89?gi=c371dbb448e8)
- the golden rule: GIGO. ***CC***'s output cannot possibly be better than your
  input (prompt).
- **never vibe code**. Plan First, Code Second. ***CC*** *excels* at planning
  and checklisting, by default, and using it as a partner, and going through
  several rounds of iteration, can net you a very neat, detailed task plan.

  **pro tip**: to force ***CC*** to *only* plan, hit 'SHIFT-TAB' to switch the
  prompt interpreting mode to "plan mode on"
