# AI-assisted science II

<div class="session-meta" markdown>
:material-calendar: Wednesday 2 Dec, 10:50–12:30
:material-account-group: <span class="pill basic">Basic</span> <span class="pill advanced">Advanced</span> (parallel rooms)
:material-laptop: Practical

:material-human-male-board: <span class="pill basic">Basic</span> Sára Veselá, Luděk Svoboda &nbsp;&nbsp; <span class="pill advanced">Advanced</span> Tomáš Preisler, Jan Stuchlý
</div>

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

        `skill-creator` is a skill for writing skills. Leave Claude with `/exit`, install it and
        start `claude` again so it loads:

        ```bash
        claude plugin install skill-creator
        claude
        ```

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

    ### Skills, and a knowledge base from your own papers

    #### Learning goals

    - Explain what a skill is, how it loads, and when to use a skill, MCP or `CLAUDE.md`
    - Turn the morning's method into a skill and run it on a new disease
    - Build a local knowledge base (RAG) from PDFs and connect it to the agent through MCP
    - Check answers from your own papers page by page, and know what still leaves your computer

    #### What we will do

    We continue in `science-lab` from [AI-assisted science I](ai-science-1.md).

    1. **Write your own skill** (~30 min). Read a real skill from the plugin, then write your own
       from `targets.md` and run it on hereditary spherocytosis.
    2. **RAG** (~10 min, slides). How a knowledge base over documents works, and when you don't
       need one.
    3. **Your papers** (~30 min). Index seven example papers and your own PDFs locally, ask
       questions, check the cited pages.
    4. **Papers + databases** (~10 min). Check what your papers say against the databases from
       the morning.
    5. **Claude Science** (~10 min, live demo). Today's pieces in one workbench.
    6. **Risks** (~10 min). What leaves your computer, and what a server or a PDF can make the
       agent do.

    #### Get started

    ```bash
    cd ~/miracle-academy/science-lab
    conda activate miracle
    claude mcp list          # pubmed and the plugin's servers from the morning
    node --version           # v22.23 or newer, installed in session I
    ```

    No Node yet? See *Get started* in [AI-assisted science I](ai-science-1.md), Advanced tab.

    ??? info "Notes from the slides"

        **RAG (retrieval-augmented generation)**: find the right pieces first, then answer from
        them. *Once, when you ingest:* PDFs → chunks (about a paragraph) → embeddings (numbers
        for meaning) → an index on disk. *Every question:* the agent's query → search (meaning
        and keywords) → the top chunks with file and page → an answer that cites `file:page`.

        | Search | Finds | Misses |
        |---|---|---|
        | Keywords | αLELY, PKLR, NCT03548220, exactly | "red cell" when the text says "erythrocyte" |
        | Meaning (embeddings) | the idea in other words | sometimes a gene symbol or an ID |
        | Hybrid (mcp-local-rag) | both, then ranked | what the search never retrieves |

        A handful of papers needs no index: the agent can read them whole. An index pays off
        with hundreds of documents, a collection you come back to, or less room in the context.
        **Retrieval decides what the model sees**: what is not retrieved, the answer cannot use.

        **Skill, MCP or `CLAUDE.md`?** Querying a database or your papers: MCP. Knowing the
        order of steps and what to do when a search finds nothing: a skill. Rules for every
        task (cite only what was retrieved, `data/` is read-only): `CLAUDE.md`. General
        knowledge: neither.

    ??? abstract "Part 1: Write your own skill"

        ##### Read a real one

        The bio-research plugin brought six skills. Start `claude` and ask:

        > Show me the description and the first steps of the single-cell-rna-qc skill from the
        > bio-research plugin. When would it start on its own?

        Look at the description: it decides when the skill loads. Only the name and the
        description sit in the context all the time; the full `SKILL.md` loads when a request
        matches it.

        ##### Write your own

        Install the skill creator (leave Claude with `/exit`):

        ```bash
        claude plugin install skill-creator
        claude
        ```

        Your method is in `targets.md` from the morning: *disease → genes (Open Targets) → drugs
        (ChEMBL) → trials (ClinicalTrials.gov), every row with its ID*.

        > /skill-creator Create a project skill named target-to-trial from what we did in
        > targets.md, and save it in .claude/skills/. It must ask when the disease name matches
        > several entries, search ChEMBL by target or drug when a search by disease finds
        > nothing, record the database IDs and the Open Targets data version, and never cite
        > from memory. Skip the evals: draft the skill and show it to me.

        Answer its questions. Then open `.claude/skills/target-to-trial/SKILL.md` and check:

        - [ ] The description says **when** to use it, in words you would type
        - [ ] Numbered steps; the rules from your prompt are there
        - [ ] It says what to write, and where

        `/exit`, start `claude` again, and run it on a new disease:

        > Use the target-to-trial skill for hereditary spherocytosis, top 5 genes.

        - [ ] Did it ask which disease entry to use?
        - [ ] Are SLC4A1, SPTB, ANK1, SPTA1 and EPB42 there? Are there drugs, and if not, does
              it say so instead of inventing one?

    ??? abstract "Part 2: Your papers"

        `papers/` holds seven open-access papers on inherited haemolytic anaemia
        (`papers/SOURCES.md`). Copy **your own PDFs** there too, if you have some you may share
        with the model provider: published papers, theses, protocols. Not unpublished or
        confidential work.

        We use [**mcp-local-rag**](https://github.com/shinpr/mcp-local-rag), an open-source MCP
        server: it cuts the PDFs into chunks, computes embeddings with a small model on **your**
        computer, keeps the index in `.rag/`, and answers searches with the chunk, the file and
        the page.

        ##### Connect it

        Leave Claude with `/exit`. Register the server for this project (one command):

        === "macOS / Linux"

            ```bash
            claude mcp add local-rag --scope project \
              -e BASE_DIR="$PWD/papers" -e DB_PATH="$PWD/.rag/db" -e CACHE_DIR="$PWD/.rag/models" \
              -- npx -y mcp-local-rag@0.23.3
            ```

        === "Windows (Git Bash)"

            ```bash
            claude mcp add local-rag --scope project \
              -e BASE_DIR="$(pwd -W)/papers" -e DB_PATH="$(pwd -W)/.rag/db" -e CACHE_DIR="$(pwd -W)/.rag/models" \
              -- cmd /c npx -y mcp-local-rag@0.23.3
            ```

        ```bash
        cat .mcp.json
        claude
        ```

        Claude asks whether to use the new project server: it comes from `.mcp.json`, a file
        anyone could have put into a project. Read what it starts, then allow it. The version is
        pinned (`@0.23.3`): without it, `npx` runs whatever version is newest that day.

        ##### Index the papers

        > Ingest all PDFs in papers/ into the local knowledge base. Then list the files with
        > their number of chunks.

        The first run downloads the embedding model (about 90 MB, once) and takes up to two
        minutes. The seven papers give about 1,360 chunks.

        ##### Ask, and check the page

        > Using only the local knowledge base, answer and cite file and page for every claim:
        >
        > 1. What is αLELY, and how common is it?
        > 2. What did mitapivat do to hepcidin and erythroferrone in adults with PK deficiency?
        > 3. How often is hereditary spherocytosis caused by a de novo mutation?
        > 4. What do my papers say about luspatercept?
        >
        > Write the answers to answers.md.

        Then open the PDF yourself at the cited page, for at least two answers:

        - [ ] The page says that, with the same numbers
        - [ ] Uncertainty kept: is a change with a confidence interval across zero called an
              "improvement"?
        - [ ] Scope kept: is a number from one study presented as true in general?
        - [ ] Question 4: does it say *not in my papers*, or does it answer from memory?

        Now ask about **your own** papers, and check one answer the same way.

        ??? tip "Why not just let the agent read the PDFs?"
            For seven papers it could. A knowledge base pays off with dozens or hundreds of
            documents, when you come back to the same collection often, or when the documents
            are too large for the context. It also costs less: only the matching chunks go into
            the context, not whole papers.

        !!! success "Checkpoint"
            `answers.md` with four answers, each with `file:page`, and two of them checked
            in the PDF.

    ??? abstract "Part 3: Papers + databases"

        Your papers are a snapshot. The databases are current.

        > The paper by van Beers (2024) in my knowledge base names the trials ACTIVATE and
        > ACTIVATE-T. Find their NCT numbers in the paper, then check in ClinicalTrials.gov their
        > status and whether results are posted, and in PubMed what has been published on
        > mitapivat in PK deficiency since 2024. Add a section "Since the paper" to answers.md,
        > with the source of every line.

        - [ ] The NCT numbers come from the paper (with the page), not from memory
        - [ ] Open one trial at `https://clinicaltrials.gov/study/<NCT>` and compare

    ??? abstract "Part 4: Claude Science (live demo)"

        **Claude Science** is Anthropic's workbench for scientists, in beta (macOS and Linux;
        Pro, Max, Team and Enterprise plans). It runs the same Claude models; what it adds is
        what you built by hand today:

        | Today, by hand | In Claude Science |
        |---|---|
        | MCP servers, added one by one | 60+ curated skills and connectors, already set up |
        | A plugin with six skills | ready toolkits: genomics, single-cell, proteomics, structural biology, chemistry |
        | You open the page and check | a reviewer agent flags wrong citations, numbers it cannot trace, figures that don't match the code |
        | Code here, figures somewhere else | figures and manuscripts next to the code that made them |

        We run it on the projector, locally on a laptop, with the morning's question:

        > For pyruvate kinase deficiency: top genes in Open Targets, drugs in ChEMBL, trials in
        > ClinicalTrials.gov. Every row with its ID, and a figure of the gene scores.

        Watch for:

        - [ ] **Where it runs**: files and compute stay on the laptop; what the model reads still
              goes to the provider
        - [ ] **What it calls**: which connectors, which disease ID; did it ask which entry?
        - [ ] **What the reviewer flags**, and what it doesn't: the empty ChEMBL answer, the
              scores

        At Charles University, Claude Science also runs on the Chimera cluster: *JupyterLab →
        Agentic Platforms*.

    ??? abstract "Part 5: Risks"

        Look at what you connected today, and answer for each: **what leaves my computer, and
        what can it make the agent do?**

        | Part | Leaves your computer | Can steer the agent |
        |---|---|---|
        | PubMed, Open Targets, ChEMBL, ClinicalTrials | your queries, to each provider | their answers land in the context |
        | mcp-local-rag | nothing by design: it runs locally (the model is downloaded once) | the text of every chunk it returns |
        | Your PDFs | every chunk the agent reads, to the model provider | text inside a PDF, even white on white |
        | `.mcp.json`, plugins | – | they start programs on your computer, as you |
        | Claude Science, local | what the model reads, to the provider; files and compute stay on your computer | what its connectors return, what it reads |

        Discuss with your neighbour: would you put a manuscript under review into `papers/`?
        Patient letters? What would you change in `.claude/settings.json`?

    #### Common problems

    ??? question "`npx: command not found`, or Node is too old"
        Install Node into the course environment (*Get started* of session I), then `conda
        deactivate && conda activate miracle` and start `claude` from that terminal. Claude Code starts the
        server with the environment of the terminal it was started from.

    ??? question "`local-rag` shows *failed* in `/mcp`"
        Run `claude mcp get local-rag` and check the three paths. On Windows they must look
        like `C:/Users/...` (that is what `pwd -W` gives), and the command must start with
        `cmd /c`. Fix with `claude mcp remove local-rag --scope project` and add it again.

    ??? question "The first ingest hangs"
        It is downloading the embedding model. Wait two minutes; on a slow network, ingest one
        file first (*"Ingest papers/Zama2020_PIEZO1_stomatocytosis.pdf"*).

    ??? question "The answer has no page numbers"
        Ask for them explicitly ("cite file and page for every claim"). For a PDF without a text
        layer (a scan), there is no text to index: mcp-local-rag does not do OCR.

    ??? question "The skill didn't start"
        Call it directly: `/target-to-trial` and the request. If it never starts on its own,
        the description doesn't match your words: ask Claude to rewrite it as "Use when …".

    #### Materials

    - Practice folder: `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/science-lab`
    - Slides: `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/ai_assisted_science_advanced.pdf`
    - [mcp-local-rag](https://github.com/shinpr/mcp-local-rag) (MIT licence)
    - [Claude Science](https://www.anthropic.com/news/claude-science-ai-workbench)
    - [Claude Code: skills](https://code.claude.com/docs/en/skills) and
      [MCP](https://code.claude.com/docs/en/mcp)

## Materials

    - Practice folder: `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/science-lab`
    - Slides: `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/ai_assisted_science_advanced.pdf`
    - [mcp-local-rag](https://github.com/shinpr/mcp-local-rag) (MIT licence)
    - [Claude Code: skills](https://code.claude.com/docs/en/skills) and
      [MCP](https://code.claude.com/docs/en/mcp)

## Materials

- [Model Context Protocol](https://modelcontextprotocol.io/)
