# AI-assisted science II

<div class="session-meta" markdown>
:material-calendar: Wednesday 2 Dec, 10:50–12:30
:material-account-group: <span class="pill basic">Basic</span> <span class="pill advanced">Advanced</span> (parallel rooms)
:material-laptop: Practical

:material-human-male-board: <span class="pill basic">Basic</span> Sára Veselá, Luděk Svoboda &nbsp;&nbsp; <span class="pill advanced">Advanced</span> Tomáš Preisler, Jan Stuchlý
</div>

!!! abstract "Draft, to be confirmed by instructors"

Building on [Part I](ai-science-1.md): **agent harnesses and toolkits** (skills, tools and
workflows that turn a general agent into a scientific assistant) and the **Model Context Protocol
(MCP)**, the open standard through which agents connect to external tools and data such as
literature databases.

=== "Basic"

    ### From literature to a pipeline: MCP and skills

    #### Learning goals

    - Explain what an MCP server gives the agent, and add one with the right scope
    - Explain what a skill is, how it loads, and when to use a skill instead of MCP
    - Create a skill with `/skill-creator` and run it as a small research pipeline
    - Check the pipeline's output, not only the agent's summary of it

    #### What we will do

    We continue in `science-lab` with the question from
    [AI-assisted science I](ai-science-1.md): *which genes cause inherited haemolytic anaemia?*

    1. **MCP:** connect a second server, Open Targets, with gene–disease data.
    2. **Skill:** turn the method from the morning into a skill.
    3. **Pipeline:** run the skill, compare the data with the literature, check the result.

    ??? info "Notes from the slides"

        **How an agent gets new abilities.** Built-in tools (read, edit, run commands, fetch web
        pages) come with Claude Code. **MCP** adds external tools and data. **Skills** teach the
        agent how to do something.

        **MCP (Model Context Protocol)** is a standard way to connect an AI application (the
        client, here Claude Code) to a server that offers *tools*, *resources* or *prompts*. A
        server is separate software and runs either on your computer (started by a command) or
        remotely (a URL). The agent decides when to call a tool; `/mcp` only manages the
        connections.

        | Scope | Command | Who sees it | Stored in |
        |---|---|---|---|
        | local (default) | `claude mcp add …` | you, in this folder | `~/.claude.json` |
        | project | `claude mcp add --scope project …` | everyone with the project; Claude asks before using it | `.mcp.json` in the project, commit it |
        | user | `claude mcp add --scope user …` | you, in all your projects | `~/.claude.json` |

        **An MCP server is code and data you let into the agent.** Your queries go to whoever
        runs it, and what it returns lands in the agent's context. Add only servers you trust,
        and treat their output like any other source.

        **A skill** is a folder with a `SKILL.md` file of instructions, plus optional
        `references/` (things the agent reads), `scripts/` (things it runs) and `assets/` (things
        it uses in the output). Project skills live in `.claude/skills/`, personal ones in
        `~/.claude/skills/`.

        **How a skill loads:** at the start, only its name and description are in the context
        (a few dozen tokens). When a request matches the description, the full `SKILL.md` loads.
        Files in `references/` and `scripts/` load only when a step needs them. A skill is an
        instruction, not a capability: it tells the agent how to use the tools it already has.

        **Designing a skill:** write the description as "Use when …" with the words a user would
        actually say. Write `SKILL.md` as numbered steps, state the decision criteria, name the
        failure modes, and point to bundled files instead of copying them in. Put anything
        deterministic (validation, parsing) in `scripts/`.

        **Skill or MCP?** Running a query against a database, or reading a schema that changes:
        MCP. Knowing which database to ask and how to judge the answer: skill. Rules for every
        task: `CLAUDE.md`. General knowledge: neither.

        **Why skills:** the method is written down once instead of re-explained every time;
        it is versioned and reviewed like code; it runs the same steps every time; and it can be
        shared with a team.

    ??? abstract "Part 1: A second MCP server"

        ##### Back to the folder

        ```bash
        cd ~/miracle-academy/science-lab
        claude mcp list
        ```

        `pubmed` from the morning is still there. Add Open Targets, a public database that scores
        how strongly each gene is associated with each disease:

        ```bash
        claude mcp add --transport http open-targets https://mcp.platform.opentargets.org/mcp
        claude mcp list
        ```

        Start `claude`, type `/mcp`, select `open-targets` and look at its tools. Then ask:

        > Using Open Targets, which genes are most strongly associated with familial haemolytic
        > anaemia? Show the top 10 with their scores, and tell me which disease entry you used.

        Allow the tools when Claude asks. Watch what it does: it first searches for the disease,
        then queries the data. Press `Ctrl+O` to see the tool calls in detail.

        - [ ] Which disease ID did it use? Your neighbour may have got a different one: the name
              matches several entries.
        - [ ] Are the scores in the answer the same as in the tool result?

        Then compare with the morning:

        > Which of these genes are not in literature.md?

        ??? tip "Sharing a server with your team"
            `claude mcp add --scope project …` writes the server into `.mcp.json` in the
            project. Commit it, and everyone who opens the project gets the same server; Claude
            asks each of them before using it. Not needed today.

    ??? abstract "Part 2: Turn the method into a skill"

        Your method from the morning: *get candidate genes, check each one in the literature,
        record the evidence*. Now with Open Targets as the source of the candidate genes.

        ##### Write the method down

        Before a skill can follow your method, you have to say exactly what it is. Ask:

        > Help me write skill_requirements.md for a skill named gene-evidence. For a disease, it
        > gets the top genes from Open Targets, checks each gene in PubMed, and writes the
        > evidence to evidence.md. Use the headings Goal, When to use it, Tools, Steps, Rules,
        > Output. Read literature.md to see how I checked the literature this morning, and ask
        > me before deciding anything I haven't said.

        Answer its questions, then read the file and make sure it says:

        - [ ] What to do when the disease name matches several entries in Open Targets
        - [ ] What counts as `supported`, `borderline` and `not found`
        - [ ] Cite only PMIDs retrieved in this session; never change `data/`
        - [ ] What `evidence.md` contains: a table, the disagreements with `literature.md`, and
              the date, disease ID and Open Targets data version

        Edit it yourself or ask Claude to change it. This file is your method; the skill only
        carries it out.

        ##### Install the skill creator

        `skill-creator` is a skill for writing skills. Install it inside Claude:

        ```text
        /plugin install skill-creator@claude-plugins-official
        ```

        Leave Claude with `/exit` and start `claude` again so the plugin loads.

        ##### Create the skill

        > /skill-creator Create a project skill named gene-evidence from skill_requirements.md
        > and save it in .claude/skills/. Skip the evals and the description optimisation: draft
        > the skill and show it to me.

        The skill creator asks questions first. Answer them; if you don't know, say what you
        would want as a researcher.

        ##### Read what it wrote

        ```bash
        ls -R .claude/skills
        ```

        Open `.claude/skills/gene-evidence/SKILL.md` and check:

        - [ ] The description says **when** to use the skill, in words you would actually type
        - [ ] The steps are numbered and match your `skill_requirements.md`
        - [ ] The rules are there: only retrieved PMIDs, ask when the disease is ambiguous,
              don't touch `data/`

        If something is missing, ask Claude to fix it in `SKILL.md`. Then `/exit`, start
        `claude` again, type `/` and find `gene-evidence` in the list.

    ??? abstract "Part 3: Run the pipeline"

        > Use the gene-evidence skill for familial haemolytic anaemia, top 15 genes.

        Allow the tools when Claude asks. If the skill works as written, Claude first asks you
        which disease entry to use.

        ##### Check the result

        Open `evidence.md` yourself; don't rely on the summary in the chat.

        - [ ] Pick one `supported` and one `borderline` or `not found` gene. Open their PMIDs at
              `https://pubmed.ncbi.nlm.nih.gov/<PMID>/`: do the papers say that?
        - [ ] Look at **Disagreements**. Is there a gene the database ranks high that the
              literature does not call a cause of haemolytic anaemia?
        - [ ] Compare with your neighbour: same disease ID, same genes, same classification?

        ##### Run it again

        Type `/clear` and run the same request again. Is `evidence.md` the same? What changed,
        and why: the model, the data, or the search?

        ##### What you have now

        - [ ] Two MCP servers: literature and data
        - [ ] A skill that writes down your method, in `.claude/skills/gene-evidence/`
        - [ ] `evidence.md`, with references you checked yourself

        ??? question "The skill didn't start"
            Call it directly: type `/gene-evidence` followed by the request. If it never starts
            on its own, the description in `SKILL.md` doesn't match the words you use. Ask
            Claude to rewrite it as "Use when …".

    #### Materials

    - Practice folder: `Miracle-Winter-Academy/miracle-ai-assisted-science-basics/science-lab`
    - Slides (AI-assisted science I and II): `Miracle-Winter-Academy/miracle-ai-assisted-science-basics/ai_assisted_science_basic.pdf`
    - [Open Targets Platform](https://platform.opentargets.org/)
    - [Claude Code: MCP](https://code.claude.com/docs/en/mcp) and [skills](https://code.claude.com/docs/en/skills)

=== "Advanced"

    ### Learning goals

    - Compose skills, tools and workflows into an agent toolkit for your own research
    - Connect the agent to external tools and data with MCP
    - Evaluate the risks of giving an agent access to real systems

    ### What we will do

    1. **Harness anatomy:** tools, skills, hooks, sub-agents; how they combine.
    2. **Write a skill** for a task from your own research and test it.
    3. **MCP integration:** configure several MCP servers (literature, databases, local files) and
       build a workflow that combines them.
    4. **Risk review:** what data leaves your machine, what the agent can change, and how to audit it.

## Materials

- [Model Context Protocol](https://modelcontextprotocol.io/)
