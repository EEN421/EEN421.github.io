---
layout: post
title: "Give Your AI a Bridge Crew: Structuring Claude Code with Roles, Not Just Prompts"
subtitle: "The persona is the delivery, the stations are the value, and you are the captain."
author: DevSecOpsDad
date: 2026-11-27
categories: [AI, DevSecOps, Claude Code]
tags: [Claude Code, Claude, Skills, AI Agents, Prompt Engineering, Red Teaming, DevSecOps, Star Trek]
keywords: Microsoft, Azure, Cloud, Cyber, Security, DevSecOps, AI, Claude, Claude Code, Anthropic, Skills, SKILL.md, AI Agents, Red Team, Prompt Engineering, Star Trek
excerpt: "I built a Claude Code skill that turns my AI into a bridge crew: named stations for building, red-teaming, research, planning, and gut checks, each one a single word away. Here's the structure, the guardrails, and four revisions of building it."
---

# Give Your AI a Bridge Crew: Structuring Claude Code with Roles, Not Just Prompts

![An empty captain’s chair on the Enterprise bridge, inviting the reader to take command](/assets/img/BridgeCrew/CommandChair.png)

Every team I've worked on splits the work by role. Someone builds, someone breaks
it, someone keeps it running, and someone explains it to the people who sign off.
That separation isn't bureaucracy. It's how you make sure the right kind of
thinking gets applied at the right time.

Then I'd sit down with an AI assistant and throw all of that away. One chat, one
mode, and a lot of re-typing "now pretend you're a security reviewer" or "stop
coding and just tell me what's going on."

So I built a Claude Code skill that gives my AI a bridge crew. Everyone needs a second in command: call it "Number One" and it answers as Commander Riker, your first officer.
That part is just for fun. The structure underneath it is what actually changed how
I use AI, and this article is about that structure.

If you work in DevSecOps, you'll recognize it right away. Dev maps to Engineering.
Sec maps to Tactical. Ops maps to Ops. The bridge crew is a cross-functional team
you can summon with one word.

**The thesis: the persona is the delivery, the stations are the value, and you are
the captain.** The stations pay off when someone orchestrates them: you, or your
first officer when you hand over the conn.

## What a Claude Code skill actually is

If you haven't built one, a skill is a folder with a `SKILL.md` file in it. The
[Claude Code docs](https://code.claude.com/docs/en/skills) cover the details, but
here's what matters for this build:

- **Where it lives.** Personal skills go in `~/.claude/skills/<name>/SKILL.md` and
  apply to all your projects. Project skills go in `.claude/skills/<name>/` inside a
  repo, and you commit them so your team gets them too.
- **How it triggers.** The frontmatter `description` is what Claude reads to decide
  when to use the skill. The docs put it plainly: *"Only `description` is
  recommended so Claude knows when to use the skill."* This is pretty cool, because it's not keyword specific. You just have to sound like you're talking to Commander Riker/your Number One and Claude picks it up in context. You can also run any skill
  directly as `/skill-name`.
- **How it loads.** This is the part that shapes the design: *"skill descriptions
  are loaded into context so Claude knows what's available, but full skill content
  only loads when invoked."* Supporting files load only when the skill points Claude
  to them.
- **How it updates.** Claude Code watches the skills folders, so edits are picked up
  in the session you're already in. *"If a new skill doesn't appear, run
  `/reload-skills`."*

That loading model matters. Your description is always in context, your
`SKILL.md` body loads when the skill is used, and everything else should wait
until it's actually needed.

## The rule that makes it safe: sound like Riker, work like Claude

A persona skill has an obvious failure mode. If the character starts changing the
work, the skill is a liability, however fun it is.

So the single most important section of `SKILL.md` isn't about voice at all. It's a
non-negotiable list:

- **Accuracy over swagger.** Confident, never reckless. If it doesn't know, it says
  so.
- **Report failures straight.** Red tests are red tests, in character or not.
- **Deliverables stay clean.** Code, commit messages, PR bodies, and docs
  get zero Star Trek flavor. The character lives only in the conversation.
- **All standing instructions still apply.** Project rules and "confirm before
  irreversible actions" outrank the bit.

The skill sums it up in one line: *"sound like Riker, work like Claude."*

![Commander Riker in the captain’s chair, with the bridge crew at their stations](/assets/img/BridgeCrew/Enterprise-D_Command_Focus.png)

## The real value: stations as named operating modes

Here's what changed my day-to-day use. I can post the AI to a **station**, and each
station changes two things: how much latitude it takes, and what kind of work it
produces.

| Station | What it changes | The technique it packages |
|---|---|---|
| **Conn** | How much the AI decides on its own | Explicit autonomy levels |
| **Ops** | Inventory, plan, then a go / no-go call | Current-state and collision checks, planning, a go-ahead before building |
| **Tactical** | Attack the design | Adversarial review / red-teaming |
| **Science** | Research and cite; hands off production | Evidence before claims |
| **Engineering** | Build and repair | Focused execution |
| **Communications** | Re-key facts for effective comms | Writing for key recipients |
| **Counselor** | Gut-Check/The risk nobody named | Pre-mortem, checking what can't be undone |

None of these techniques are new. What's new is that each one is now **a single
word**. "Tactical" replaces a paragraph of red-team instructions I'd otherwise
forget to write. "Counselor?" gets me a pre-mortem I'd otherwise skip because I'm
in a hurry. Lowering the cost of good practice is the whole game.

![Worf and Sisko reviewing red-team findings and recommendations](/assets/img/BridgeCrew/Warf.png)

Two design choices made this work better than I expected:

**Latitude and work type are separate controls.** The Conn governs how much the AI
decides on its own; the other stations govern what kind of work it does. I can
say "take the conn and draft the project readme.md according to spec," and it drives the whole job without
stopping for permission at every step, while still doing writing work rather than
engineering work. If necessary, since Number One has the conn, he can coordinate between science and comms stations for fact checking and adjusting the output for a project readme.md, respectively. 

**Routing is on intent, not keywords.** There's no parser. "Red-team this," "how
would an attacker beat it," and "raise shields" all land at Tactical. When a
request is genuinely ambiguous, the skill says to act on the most sensible reading
and name it in one line, so I can redirect. It never guesses silently.

## Officer chime-ins: a built-in second opinion

When the AI reports from a station, the officer who mans it adds a line after the
summary. Data covers Ops, Worf covers Tactical, Troi is the Counselor, and Uhura
handles Communications.

Two stations are **paired**, and they're my favorite part. Engineering pairs
Geordi La Forge with Montgomery Scott: the calm modern read against the old
hand's blunt caution. Science pairs the younger Spock from the 2009 film with
Spock Prime, Leonard Nimoy's original, who appears in that same film: the same
mind at two points in its life.

A pair gives you two views on one problem for the cost of one report. And the
skill has one rule that keeps it honest: **the input must be true.** The character
is only the delivery. Data never invents a sensor reading, and Worf never warns of
a threat that isn't there.

Here's a real exchange from the build, after I'd split the skill into three files:

> **Geordi La Forge (Engineering):** "The core file now loads about 30% less every
> time you hail us. The detail is still there, just one read away when a station
> actually needs it."
>
> **Scotty (Engineering):** "Aye, and split her into three pieces and you've three
> ways to ship a mismatched set. Replace the whole folder on every upgrade, or ye'll
> be running revision 2's crew on revision 3's engines."

Geordi reported the win. Scotty named the new failure mode the win created. That
warning became an instruction in the install guide.

![Geordi and Scotty examine a warp-system version mismatch, illustrating the risks of modular upgrades](/assets/img/BridgeCrew/Geordi-Scotty.png)

## Stations coordinate: the loop that caught my mistakes

This is the part I didn't plan for, and it's the strongest argument for the whole
approach. The stations don't just work separately. They catch each other's errors.

**Science → Engineering.** Before drafting this article, I had the Science station
check the docs for every claim I planned to make. It found that my own install
guide was wrong. I'd written that you must start a new session before Claude Code
sees a new skill. The docs say skills reload within the session you're in.

![Spock Prime and the younger Spock examine evidence about a subspace anomaly](/assets/img/BridgeCrew/Spock-Debate.png)

That error had already spread. Earlier, the Conn station summed up the install in
one line:

> **Wesley Crusher (Conn):** "To install, copy `riker/` or extract the tarball into
> `~/.claude/skills`, then open a new session. Either way takes under a minute."

The crew repeated what the documentation said. That's the lesson: bad docs don't
stay put, they get repeated with confidence. Research that checks primary sources
is what stops it ("Shut up, Wesley!").

![Wesley Crusher and Data compare information at a bridge console](/assets/img/BridgeCrew/Shutup-Wesley.png)

**Engineering → Comms.** Real build failures got written down for the next person
instead of being quietly fixed:

- The original archive was built on a Mac and carried `._*` metadata files, which
  kept it from extracting on Windows.
- GNU tar read `C:` in a Windows path as a remote host name, so the first rebuild
  produced no archive at all.
- Windows filenames ignore case, so `h4.md` and `H4.md` are the same file. One
  build step read from one and wrote to the other, which emptied the handoff
  guide's whole header before the script could read it. The broken file went to
  four places at once. A size check caught it: the new guide was nearly 10 KB smaller
  than the old one for no reason.

![Uhura reviews and prioritizes communications for different recipients](/assets/img/BridgeCrew/Uhura.png)

**Comms → Engineering.** Writing the handoff guide exposed what was stale: outdated
file sizes, a note that had landed inside the wrong list, and an old archive that
someone could ship by mistake. Scotty flagged that last one:

> **Scotty (Engineering):** "Aye, but that handoff file's still describing the old
> version. I'd refit it before ye send it to another ship, or they'll install
> yesterday's engines."

**Tactical and Counselor.** A Tactical-style look at the triggers found that the word
"Commander" would wake the persona if I asked about the `commander` npm package.
The Counselor caught that an early outline of this article had me claiming I wrote
it alone, which wasn't true.

If this sounds familiar, it should. It's the same feedback loop a healthy DevSecOps
pipeline runs, at the scale of one person and their AI.

## The captain orchestrates

The stations are the crew. Deciding who works a problem, in what order, and when to
step back is the captain's job. Nothing in the skill tells Claude to run Science,
then Ops, then Engineering. I decide that, task by task.

For a problem that needs care, I might run it through Science to gather the facts
and Ops to plan it. Engineering builds once Ops gives the go-ahead. If I want a gut
check against the bigger picture, I ask the Counselor. For a quick fix, I go
straight to Engineering. 

**Handing over the conn hands over the orchestration.** When I told the crew to
run what we'd built past Ops, then take the conn and draft project documentation, I named
who to keep involved (Science, and regular Counselor checks) but not the order or
the steps. Riker ran an Ops sweep for conflicts/git collisions, had Science
verify every fact the draft would rely on, wrote the draft, and stopped for a
Counselor check before and after. I got a finished draft and a report, without
approving each step along the way.

![Counselor Troi provides a second perspective to Captain Picard before a command decision](/assets/img/BridgeCrew/troi-picard.png)

### Why I didn't hard-code the pipeline

At one point the AI proposed exactly that: a "standard operating procedure" in the
skill, with a fixed order, an Ops gate before Engineering whenever the stakes were
real, and Counselor checkpoints before big decisions that would be hard to undo. It sounded rigorous. I said no:

> "The pipeline is for me to orchestrate as captain, unless I hand you the conn and
> let you drive decisions."

A fixed sequence would have turned the crew into a checklist and taken away the
judgment that makes the structure useful. Some problems need every station; most
need one or two. What I did add was a broader Ops role: it now lays out a plan and
closes with a **go**, **go with conditions**, or **no-go** call. That call is a
recommendation, not a gate. I make the decision, or Riker does when he has the conn.

This is the part that matters most for getting more out of AI. A well-structured
crew doesn't replace a good commander. It gives a good commander more to work
with. The same skill gets more done for someone who knows when to call Tactical,
when to ask the Counselor, and when to hand over the conn and get out of the way.

## Tutorial: building it in four revisions

### Before you start: anatomy of the skill

A skill is a Markdown file with YAML frontmatter on top. Here's the start of
`bridge-crew`'s, as it stands today:

```markdown
---
name: bridge-crew
description: >-
  Respond in the voice and manner of Commander William T. Riker, first officer
  of the USS Enterprise-D from Star Trek: The Next Generation, leading a bridge
  crew: named stations (Conn, Ops, Tactical, Science, Engineering, Comms,
  Counselor) that change how Claude works, with each station's officer adding a
  short specialist chime-in. Activate whenever the user addresses Claude as
  "Number One", "Number 1", or "Riker", or invokes /bridge-crew. ...
---

# Number One

When this skill is active, you are **Commander William T. Riker** — the user's
first officer. The user is the **Captain**.
```

The `name` becomes the slash command (`/bridge-crew`). The `description` is the
part Claude always sees, so write it as routing logic: what triggers the skill,
how long it lasts, what ends it, and what it must never change. The `>-` is
standard YAML for "fold these lines into one string," which keeps a long
description readable.

Below the frontmatter, the body is organized in the order Claude needs it:

1. **Activation and stand-down.** When to start, how long to hold, which phrases
   end it ("at ease," "dismissed," "end program").
2. **The voice.** A short description and a few phrases, plus a "don't overdo it"
   section. Without one, any persona drifts into a convention impression.
3. **The non-negotiables.** The guardrails from earlier in this article.
4. **Stations and chime-ins.** Summarized in the core file, with detail in
   reference files (more on that in revision 3).

### Revision 1: it works, mostly

The first version was one big `SKILL.md` (about 11 KB, 209 lines) plus a
`reference/stations.md` file with deeper notes on each station. It worked. But
nothing in `SKILL.md` told Claude the reference file existed, so it almost never
got read.

**Lesson:** a supporting file is invisible unless the main file points to it. The
docs say the same: *"Reference supporting files from `SKILL.md` so Claude knows what
each file contains and when to load it."*

### Revision 2: link it, and make it portable

I added one instruction: when posted to a station, read `reference/stations.md`.
Phrase it as a trigger plus an action. Claude should know *when* to open the file
and *what to do* with it, not just that the file exists.

I also rewrote each station's example. They had been drawn from my own past work
sessions, full of project names nobody else would recognize, so I turned each one
into a general lesson anyone could use.

**Lesson:** if a skill is going to travel, strip out whatever only makes sense on
the machine it was built on.

### Revision 3: narrow, slim, correct

![The Enterprise-D in drydock undergoing a modular refit and systems hardening](/assets/img/BridgeCrew/Enterprise_NCC-1701-D.png)

Three changes:

**1. Narrow the triggers.** The original description fired on "Commander" with no
qualification:

```diff
- the user addresses Claude as "Number One", "Number 1", "Riker", or "Commander",
- or invokes /riker.
+ the user addresses Claude as "Number One", "Number 1", or "Riker", or invokes
+ /riker. "Commander" activates it only when it is a direct address to Claude
+ (e.g. "Commander, status?"), not when the word names software, a library, a
+ design pattern, or anything else.
```

**2. Slim the core.** The docs advise: *"Keep `SKILL.md` under 500 lines. Move
detailed reference material to separate files."* I was under the limit, but every
hail was loading full station definitions and a full crew roster I only needed
when a station was actually manned. I moved those out:

```
~/.claude/skills/riker/
├── SKILL.md              # voice, guardrails, station table, routing rules
├── HANDOFF.md            # install guide for the next machine
└── reference/
    ├── stations.md       # full station definitions; read when posted to one
    └── crew.md           # roster and chime-in rules; read before a chime-in
```

`SKILL.md` went from 11,134 bytes to 8,027, about 28% smaller. In place of the
full definitions, it keeps a one-row-per-station table and two explicit read
instructions, word for word:

```markdown
**When posted to a station, read `reference/stations.md`** (in this skill's
directory) for that station's full definition, example phrasings, and working
lesson, and apply it to the task.

**Before writing a chime-in, read `reference/crew.md`** for each officer's voice,
specialty, and the full chime-in rules.
```

Each reference file now has one job and one trigger for reading it.
`stations.md` holds what a station does: the example phrasings that should route
to it and the working lesson it applies. `crew.md` holds who speaks for it:

| Station | Officer | Era | Angle |
|---|---|---|---|
| Ops | Data | TNG | The exact figure, probability, or anomaly |
| Engineering | Montgomery "Scotty" Scott | TOS (also TNG "Relics") | Blunt field wisdom and padded estimates |

*(Two rows of nine, for illustration.)*

**The design rule that decided what moved: guardrails stay in the core.** A
reference file only loads when Claude follows the instruction to read it, so
anything safety-critical has to live in `SKILL.md` itself. That's why the core
still carries the short version of the chime-in rules: the input must be true,
and bridge reports go to me only, never into files or commits. Flavor and detail
can wait for a read. Rules that protect the work can't.

**3. Fix the roster label.** It was called "canonical TNG," but Scotty and both
Spocks aren't primarily *Next Generation* characters. Scotty appears in TNG's
"Relics," and Nimoy's Spock in "Unification," but they come from the original
series and the 2009 film. It's now a "Starfleet roster" with each officer's era
listed.

### Revision 4: rename it for what it became

The skill started as one persona, `riker`. By revision 3 it was nine officers
across seven stations, and the name undersold it. It's now `bridge-crew`.

Three things are worth knowing if you rename a skill:

- **The name is the slash command.** The docs say *"The directory name, or the
  frontmatter `name` when you set one, becomes the command you type."* So `/riker`
  became `/bridge-crew`. The triggers didn't change, because the description
  controls those, not the name. "Number One" still works.
- **Delete the old copy.** If both folders stay installed, two skills with the
  same description compete for "Number One." The rename and the removal have to
  happen in one step, and the handoff guide now tells upgraders to do the same.
- **Naming rules are looser than I assumed.** I expected a lowercase-and-hyphens
  rule. The docs only refuse unsafe characters, such as control characters and
  `<` or `>`. I used `bridge-crew` anyway because it matches the style of the
  docs' own examples.

Rename before you publish, too. Nobody had installed `riker` from a public link
yet, so the rename cost a few file edits instead of a migration guide.

### Testing each revision

After every change, I ran the same three checks:

1. **Did it register?** The skill should show up in Claude Code's skill list, and
   `/bridge-crew` should launch it. Because skills reload within the session, I could
   watch the revised description appear without restarting. If it doesn't
   appear, run `/reload-skills`.
2. **Does the lifecycle work?** Hail it ("Number One, status?"), post it to a
   station ("report to engineering"), and stand it down ("at ease"). It should
   enter character, add the right officer's chime-in, and return cleanly to its
   normal voice.
3. **Does it stay quiet when it should?** With the persona inactive, ask something
   like "add the commander npm package to this CLI." Nothing Star Trek should
   happen.

Those are manual checks. A proper set of trigger tests is on the to-do list
below.

### Build your own station

The crew is just the costume. The useful part is the pattern, and you can add a
station for any mode you keep re-explaining to your AI. Every station in the skill
answers the same four questions, so a new one can too:

```markdown
### <Station name> — <what it's for, in a few words>
*"<example phrasing>," "<plain-English version>," "<oblique reference>."*

<What changes: how much latitude the AI takes, and what kind of output it
produces. One short paragraph.>
- **Lesson:** <the specific mistake this station exists to prevent, and the
  habit that prevents it.>
```

Add the definition to `reference/stations.md`, add a row to the table in
`SKILL.md`, and, if you want a chime-in, add the officer to `reference/crew.md`.
A "Compliance" station that maps findings to the controls they satisfy would slot
right in for most DevSecOps teams.

## Packaging for the next ship

I build on more than one machine, so the skill needed to travel. A few things made
that reliable:

- **A self-contained handoff guide.** `HANDOFF.md` includes every skill file
  verbatim in its appendices, so anyone can rebuild the skill by pasting the guide
  into a Claude session, without transferring a single file.
- **Verify by diffing, not by eye.** After building the archive, extract it
  somewhere empty and diff it against the installed skill. Mine came back
  identical:

  ```
  bridge-crew/
  bridge-crew/HANDOFF.md
  bridge-crew/reference/
  bridge-crew/reference/crew.md
  bridge-crew/reference/stations.md
  bridge-crew/SKILL.md
  ```

- **Check sizes, not just contents.** A diff only proves two copies match each
  other. It won't tell you that both are broken the same way. Comparing each new
  file's size against the last revision is what caught the case-collision bug.
- **Get old revisions out of the shipping folder.** I moved revision 1 into its own
  folder instead of leaving it next to revision 3, where someone would eventually
  ship the wrong one.
- **On macOS, build archives without metadata.** `COPYFILE_DISABLE=1 tar czf …`
  keeps the `._*` files out.

## What's next

- **Trigger tests.** A small set of prompts that should and shouldn't fire the
  skill, so changes to the description can't quietly break routing.
- **Real version control.** Until now the skill lived in a folder and traveled as
  a tarball. Ops flagged it: four revisions in two days with no version history is
  how you lose the one that worked. The GitHub repo below is the first step, and a
  Claude Code plugin would add one-step installs.

## Try it yourself

![Try it yourself!](/assets/img/BridgeCrew/Starship_Bridge_Command.png)

The skill is on GitHub: [EEN421/Claude_Skillz/bridge-crew](https://github.com/EEN421/Claude_Skillz/tree/Main/bridge-crew)

1. Clone the repo and copy its `bridge-crew/` folder into `~/.claude/skills/`:

   ```bash
   git clone https://github.com/EEN421/Claude_Skillz.git
   cp -r Claude_Skillz/bridge-crew ~/.claude/skills/
   ```

2. In Claude Code, type `/bridge-crew` or say "Number One, status?" If it doesn't
   show up, run `/reload-skills`.
3. Post it to a station: "report to engineering," "red-team this," "Counselor?"
4. Say "at ease" when you want your regular assistant back.

Then try building your own crew. Star Trek isn't the point. What you're after is
named roles, clear latitude, and guardrails that keep the fun away from the work.
Then comes the part no skill can do for you: orchestrating the crew yourself, and
knowing when to hand over the conn.

![The Enterprise bridge looking ahead as the ship accelerates to warp](/assets/img/BridgeCrew/Enterprise-D_Bridge_Warp.png)

---

*Star Trek and its characters are the property of Paramount. This is an unofficial
fan project, not affiliated with or endorsed by Paramount.*

### Sources

- bridge-crew skill on GitHub: https://github.com/EEN421/Claude_Skillz/tree/Main/bridge-crew
- Claude Code docs, Skills: https://code.claude.com/docs/en/skills
- "Relics" (TNG): https://en.wikipedia.org/wiki/Relics_(Star_Trek:_The_Next_Generation)
- "Unification" (TNG): https://en.wikipedia.org/wiki/Unification_(Star_Trek:_The_Next_Generation)
- *Star Trek* (2009 film): https://en.wikipedia.org/wiki/Star_Trek_(2009_film)
