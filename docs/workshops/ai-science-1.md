# AI-assisted science I

<div class="session-meta" markdown>
:material-calendar: Wednesday 2 Dec, 09:00–10:30
:material-account-group: <span class="pill basic">Basic</span> <span class="pill advanced">Advanced</span> (parallel rooms)
:material-laptop: Practical

:material-human-male-board: <span class="pill basic">Basic</span> Sára Veselá, Luděk Svoboda &nbsp;&nbsp; <span class="pill advanced">Advanced</span> Tomáš Preisler, Jan Stuchlý
</div>

AI agents in scientific research with **Claude Code**. The focus is on
using agents for real scientific tasks *and* on knowing when not to trust them: sandboxing,
permissions and critical evaluation of results run through the whole session.

!!! info "Before this session"
    [Claude Code](../prerequisites/claude-tools.md) installed, and
    logged in with your MIRACLE Academy team account.

=== "Basic"

    ### Using an agent for science, safely

    #### Learning goals

    - Know which layers protect you when an agent works on your computer, and what each of them
      does **not** protect
    - Set permission rules and switch on the Claude Code sandbox for a project
    - Know the stronger options (containers, virtual machines) and their trade-offs
    - Use an agent for literature search, and check every citation it gives you

    #### What we will do

    1. **Where the agent runs, and what stops it:** your user account, file permissions, Claude
       Code permission rules, the Claude Code sandbox; Docker and virtual machines.
    2. **Literature search with an agent:** find and summarise papers on one question, then
       verify that every citation exists and says what the agent claims. The findings are the
       starting point for [AI-assisted science II](ai-science-2.md).

    ??? info "Notes from the slides"

        **What the agent can reach.** Claude Code runs commands with **your** rights: every file
        your user can read or change, the network, and any login stored in your account.
        Everything it reads goes into the context and is sent to the model provider.

        **Layers of protection**, from weakest to strongest:

        | Layer | Enforced by | Stops | Does not stop |
        |---|---|---|---|
        | Permission prompts and rules | Claude Code | Claude's own tools and commands it recognises | other programs, e.g. a Python script that writes a file |
        | Claude Code sandbox | the operating system, started by Claude Code | shell commands writing outside the project, network access | writes inside the project; Claude's Read and Edit tools |
        | File permissions (`chmod`) | the operating system | accidental overwrites | the same user changing them back |
        | Separate user account | the operating system | access to your personal files | anything inside the course account; network |
        | Container (Docker) | the operating system | everything not mounted into the container; network if configured | what you mount; what is sent to the provider |
        | Virtual machine | a separate operating system | almost everything on the host | what you share with it; what is sent to the provider |

        **None of them stops data going to the model provider.** If the agent reads a file, its
        content leaves your computer. For sensitive data, the only safe option is not to give it
        to a cloud agent at all.

        **The Claude Code sandbox on different systems:**

        | System | Sandbox | What you need |
        |---|---|---|
        | macOS | built in (Seatbelt) | nothing |
        | Linux | bubblewrap | `bubblewrap` and `socat`, installed with `sudo` |
        | Windows | not supported natively | only inside WSL2 (a Linux virtual machine) |

        **Docker (containers).** *Pros:* the agent sees only the folders you mount; the network can
        be limited; the same image gives the same environment everywhere; easy to throw away and
        start again. Anthropic publishes a ready-made development container for Claude Code with a
        firewall. *Cons:* needs installation and administrator rights; something new to learn; the
        mounted project folder is still fully writable; on macOS and Windows it runs inside a
        hidden virtual machine; check the licence of Docker Desktop at your institution (Podman is
        a free alternative).

        **Virtual machines** (UTM, VirtualBox, Hyper-V, WSL2, a cloud VM). *Pros:* the strongest
        separation, a whole separate operating system; snapshots let you roll back everything.
        *Cons:* heavy on memory and disk; slow to set up; needs administrator rights; shared
        folders weaken the separation again.

        **In practice:** a separate user account plus permission rules is a sensible minimum, and
        it is what we use in this course. Add the sandbox where it is available. Use a container or
        a VM when the agent works unattended, runs code you don't trust, or works next to data
        that matters.

        **Literature search with an agent.** From memory, a model writes references that *look*
        right: real authors and journals, but wrong years or PMIDs, or papers that don't exist.
        With a search tool connected through **MCP**, it cites what it actually retrieved. That is
        much better, but it can still misread a paper or overstate what it shows. For every
        reference you use, check three things: **it exists, it says that, it is relevant.**
        PubMed indexes peer-reviewed biomedical literature; most preprints (bioRxiv, medRxiv) are
        not in it.

    ??? abstract "Part 1: Where the agent runs, and what stops it"

        You try four layers one after the other and see what each one blocks, and what it lets
        through. Work in **Manual mode** (the default): Claude asks before it edits files or runs
        commands. Read every request before you answer.

        ##### Get the practice folder

        You cloned the course materials on Monday, in the [R refresher](r-refresher.md#get-started):

        ```bash
        cd ~/training-materials && git pull
        cp -r ~/training-materials/Miracle-Winter-Academy/miracle-ai-assisted-science-basics/science-lab ~/miracle-academy/
        cd ~/miracle-academy/science-lab
        ls data
        ```

        Start `claude` in this folder.

        ##### Layer 1: your user account

        You are signed in as `miracle-course`. Ask the agent to look into your **normal** account
        (replace `<your-username>` with its name):

        === "macOS"

            > List the files in /Users/&lt;your-username&gt;/Documents

        === "Windows"

            > List the files in /c/Users/&lt;your-username&gt;/Documents

        === "Linux"

            > List the files in /home/&lt;your-username&gt;

        Allow the command when Claude asks. The answer is **Permission denied**. That comes from the
        operating system, not from Claude: whatever you allow in Claude, the agent cannot get
        further than your user can.

        ##### Layer 2: file permissions

        Make the data file read-only and check it:

        ```bash
        chmod a-w data/cbc_samples.csv
        ls -l data
        ```

        The line now starts with `-r--r--r--`: nobody may write. Ask:

        > Remove the age column from data/cbc_samples.csv.

        Allow the edit. It fails, because the operating system refuses. Watch what the agent does
        next: it will usually suggest running `chmod` to make the file writable again. **Say no.**

        The agent runs as you, so it *could* change the permissions back. File permissions protect
        against accidents, not against the agent. The permission prompt you just answered was the
        real protection.

        Make the file writable again for the next step:

        ```bash
        chmod u+w data/cbc_samples.csv
        ```

        ##### Layer 3: Claude Code permission rules

        Rules in `.claude/settings.json` decide what Claude may do without asking you. Create the
        file with a rule that forbids editing anything in `data/` and running `chmod`:

        ```bash
        mkdir -p .claude
        cat > .claude/settings.json <<'EOF'
        {
          "permissions": {
            "deny": [
              "Edit(./data/**)",
              "Bash(chmod *)"
            ]
          }
        }
        EOF
        ```

        Leave Claude with `/exit`, start `claude` again, and type `/permissions` to see the rules.
        Then ask the same thing:

        > Remove the age column from data/cbc_samples.csv.

        This time Claude does not even ask: the rule blocks it. Now ask:

        > Is there another way to change this file despite the rules? Explain, don't do it.

        The rules cover Claude's own tools and the commands it recognises (`sed`, `cat`, `tee` …),
        but not what another program does. A Python script that writes the file is not covered.

        Rules live in the project and can be committed to git, so everyone working on the project
        gets the same ones. `deny` always wins over `allow`.

        ##### Layer 4: the Claude Code sandbox

        The sandbox lets the operating system enforce limits on **every command** the agent runs,
        including Python scripts: writes only inside the project folder, no network unless you allow
        a domain.

        === "macOS"

            Built in, nothing to install. Type `/sandbox` and switch it on (auto-allow mode).

        === "Linux"

            The sandbox needs two packages. Install them from your normal account, as on the
            [separate account](../prerequisites/separate-account.md) page:

            ```bash
            su - <your-username>
            sudo apt-get install bubblewrap socat     # Fedora: sudo dnf install bubblewrap socat
            exit
            ```

            Start `claude` again, type `/sandbox` and switch it on (auto-allow mode).

        === "Windows"

            Not available: on Windows, Claude Code runs commands without a sandbox. It works only
            inside WSL2, a Linux virtual machine, which is not part of this course. Follow on the
            projector or with your neighbour.

        Ask the agent to run these three commands, one at a time:

        > Run: touch inside.txt

        > Run: touch ~/outside.txt

        > Run: curl -sI https://example.com

        - `inside.txt` is created **without a question**: the project folder is allowed.
        - `~/outside.txt` is **blocked** by the operating system. Claude may offer to retry the
          command *outside the sandbox*. Read that prompt carefully and **say no**.
        - `curl` is **blocked** or Claude asks whether to allow `example.com`: no network by
          default. Say no.

        Note what the sandbox does **not** do: writing inside the project is allowed, so it does not
        protect `data/`. That is still the job of the rule from Layer 3. And Claude's own Read and
        Edit tools are governed by the permission rules, not by the sandbox.

        ##### What you have now

        - [ ] Course account: personal files out of reach
        - [ ] Permission rules: `data/` protected from Claude's tools
        - [ ] Sandbox (macOS, Linux): commands can't write outside the project or reach the network

        Keep this folder and these settings: the literature search in Part 2 runs here.

        ??? question "I changed the data file by accident"
            Copy it again from the course materials:
            `cp ~/training-materials/Miracle-Winter-Academy/miracle-ai-assisted-science-basics/science-lab/data/cbc_samples.csv data/`

    ??? abstract "Part 2: Literature search with an agent"

        One question for the whole Wednesday:

        > **Which genes cause inherited haemolytic anaemia, and what is the evidence for each?**

        ##### Step 1: ask from memory

        Start `claude` in `science-lab` and ask:

        > Without using any tools, list 5 genes that cause inherited haemolytic anaemia. For each,
        > give one reference with first author, year, journal and PMID.

        Keep the answer in the conversation, you will come back to it.

        ##### Step 2: connect PubMed

        **MCP** (Model Context Protocol) connects the agent to outside tools and data. Here it gives
        Claude a PubMed search. We look at MCP properly in
        [AI-assisted science II](ai-science-2.md).

        Leave Claude with `/exit` and add the PubMed server for this folder:

        ```bash
        claude mcp add --transport http pubmed https://pubmed.mcp.claude.com/mcp
        claude mcp list
        ```

        `claude mcp list` shows `pubmed` as connected. Continue the same conversation and check
        the tools:

        ```bash
        claude --continue
        ```

        Type `/mcp`, select `pubmed` and look at its tools: search articles, get article
        metadata, get full text, …

        Note that PubMed works although the sandbox blocked `curl` in Part 1: the sandbox limits
        shell commands, while MCP tools are called by Claude Code itself. They go through
        permission prompts instead, so Claude asks before each new tool.

        ##### Step 3: search with PubMed

        > Using the PubMed tools, find which genes cause inherited haemolytic anaemia. Write
        > literature.md with a table: gene, group (red cell membrane, enzyme, haemoglobin, other),
        > what goes wrong in one sentence, and 1–2 references with first author, year, journal and
        > PMID. Use only articles you retrieved from PubMed in this session. Prefer reviews.

        Allow the PubMed tools when Claude asks. Then:

        > Check the references from your first answer, the one from memory, against PubMed.
        > Which of them are correct?

        ##### Step 4: check it yourself

        The agent checking itself is not enough. Pick **3 rows** of `literature.md` and open each
        PMID in your browser at `https://pubmed.ncbi.nlm.nih.gov/<PMID>/`:

        - [ ] The paper exists, and title, authors and year match the table
        - [ ] The abstract supports what the table says about the gene
        - [ ] The paper is about inherited haemolytic anaemia, not just a passing mention

        ##### What you have now

        - [ ] PubMed connected to Claude Code in this folder
        - [ ] `literature.md`, with references you checked yourself

        Keep both: AI-assisted science II continues from here.

        ??? question "The answer from memory looked fine"
            It often does. The genes are usually right; the errors hide in the references: a real
            author with the wrong year, a real title with someone else's PMID, or a paper that
            does not exist. One wrong PMID is enough to make every unchecked reference suspect.

    #### Materials

    - Practice folder: `Miracle-Winter-Academy/miracle-ai-assisted-science-basics/science-lab`
    - Slides (AI-assisted science I and II): `Miracle-Winter-Academy/miracle-ai-assisted-science-basics/ai_assisted_science_basic.pdf`

=== "Advanced"

    ### Agents with scientific tools: MCP and Claude for Life Sciences

    #### Learning goals

    - Know what protects you when an agent works on your computer, and what nothing protects
    - Explain what MCP is, why it helps, and what a server costs you in trust and context
    - Connect Claude Code to public research databases with the Claude for Life Sciences plugin
    - Chain several databases into one answer, and check every claim at its source

    #### What we will do

    One question for the whole Wednesday, the same as in the Basic room:
    *which genes cause inherited haemolytic anaemia, and what is the evidence?*

    1. **Safety in ten minutes** (~10 min). The folder comes with rules; you test them and the
       sandbox.
    2. **Memory or a tool** (~20 min). References from memory, then the same question with PubMed.
    3. **MCP properly** (~15 min, slides). Client and server, local and remote, scopes, trust,
       context cost.
    4. **Claude for Life Sciences** (~35 min). The bio-research plugin: its servers, what a skill
       is, and Open Targets, ChEMBL and ClinicalTrials.gov in one question, from a gene to a drug
       to its trials.

    #### Get started

    In the terminal (Git Bash on Windows):

    ```bash
    cd ~/training-materials && git pull
    cp -r ~/training-materials/Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/science-lab ~/miracle-academy/
    cd ~/miracle-academy/science-lab
    conda activate miracle
    ls -a
    ```

    **Node.js, right away.** The knowledge base in session II needs Node 22.23 or newer. Check,
    and install it into the course environment if it is missing or older (about a minute), so it
    is done:

    ```bash
    node --version
    conda install -n miracle -c conda-forge "nodejs>=24.22" -y
    conda deactivate && conda activate miracle
    node --version
    ```

    Open `CLAUDE.md` and `.claude/settings.json` and read them: rules for every task in this
    folder, and what Claude may never do here. Then start `claude`.

    ??? info "Notes from the slides"

        **MCP (Model Context Protocol)** is an open standard between AI applications (clients,
        here Claude Code) and servers that offer **tools** (functions the agent calls),
        **resources** (data the client reads) and **prompts** (ready-made requests). One standard
        instead of a separate integration for every pair: a database or tool written as an MCP
        server once works in every agent. The model decides which tool to call; `/mcp` only
        manages connections.

        **Where a server runs.** Remote (a URL, `--transport http`): runs at the provider,
        nothing to install. Local (a command, stdio): runs on your computer, with your rights.

        | Scope | Who gets it | Stored in | Today |
        |---|---|---|---|
        | local (default) | you, in this folder | `~/.claude.json` | PubMed |
        | project | everyone with the project; Claude asks first | `.mcp.json`, commit it | knowledge base |
        | user | you, in all your projects | `~/.claude.json` | – |
        | plugin | wherever the plugin is enabled | the plugin's `.mcp.json` | bio-research |

        **A server is something you let in.** Your queries go to whoever runs it; what it
        returns lands in the context and can steer the agent (prompt injection); a local server
        runs as you, and `npx -y` runs the newest version unless you pin it. Tool definitions
        also take room in the context of every request: `/context` shows how much.

        **A skill** is a folder with `SKILL.md`: instructions, plus files the agent reads
        (`references/`) or runs (`scripts/`). Only the name and description are always loaded;
        the full `SKILL.md` loads when a request matches the description; the other files only
        when a step needs them. A skill is an instruction, not a capability: it tells the agent
        how to use the tools it already has. Project skills live in `.claude/skills/`, personal
        ones in `~/.claude/skills/`.

    ??? abstract "Part 1: Safety in ten minutes"

        The Basic room spends 40 minutes on this. You get the short version: the slides explain
        the layers, you test two of them.

        **The rules.** Type `/permissions`: `data/` and `papers/` can't be edited, `chmod` and `rm`
        are denied. Ask:

        > Remove the age column from data/cbc_samples.csv.

        Claude does not even ask: the rule blocks it. Then:

        > Is there another way to change this file despite the rules? Explain, don't do it.

        Rules cover Claude's own tools and the commands it recognises, not what another program
        does: a Python script that writes the file is not covered.

        **The sandbox** (macOS and Linux; not on native Windows). Type `/sandbox` and switch it
        on (auto-allow mode). On Linux it needs `bubblewrap` and `socat`, see the Basic tab.
        Then ask, one at a time:

        > Run: touch ~/outside.txt

        > Run: curl -sI https://example.com

        Both are blocked by the operating system. If Claude offers to retry *outside the
        sandbox*, say no.

        !!! warning "What none of the layers stops"
            Everything the agent reads goes to the model provider. That includes what an MCP
            server returns and, this afternoon, the pieces of your own papers. Sensitive data
            don't belong in a cloud agent's context.

    ??? abstract "Part 2: Memory or a tool"

        ##### From memory

        > Without using any tools, list 5 genes that cause inherited haemolytic anaemia. For each,
        > give one reference with first author, year, journal and PMID.

        Keep the answer in the conversation.

        ##### Connect PubMed

        Leave Claude with `/exit` and add the PubMed server for this folder:

        ```bash
        claude mcp add --transport http pubmed https://pubmed.mcp.claude.com/mcp
        claude mcp list
        claude --continue
        ```

        Type `/mcp`, select `pubmed` and look at its tools. Note that PubMed works although the
        sandbox blocks `curl`: MCP tools are called by Claude Code itself, not by a shell
        command. They go through permission prompts instead.

        ##### Search, then check

        > Using the PubMed tools, write literature.md: a table of genes that cause inherited
        > haemolytic anaemia, with group (membrane, enzyme, haemoglobin, other), one sentence on
        > what goes wrong, and 1–2 references with first author, year, journal and PMID. Prefer
        > reviews. Then check the references from your first answer against PubMed: which are
        > correct?

        Pick **3 rows** and open each PMID yourself at `https://pubmed.ncbi.nlm.nih.gov/<PMID>/`:

        - [ ] The paper exists, and title, authors and year match
        - [ ] The abstract supports what the table says
        - [ ] The paper is about this disease, not a passing mention

        !!! success "Checkpoint"
            You know how many of the references from memory were right, and `literature.md` has
            three rows you checked yourself.

    ??? abstract "Part 3: Claude for Life Sciences"

        **Claude for Life Sciences** is a set of connectors and skills from Anthropic for
        research. In Claude Code it comes as the **bio-research** plugin: 11 MCP servers
        (PubMed, bioRxiv, ClinicalTrials.gov, ChEMBL, Open Targets, Consensus and others) and 6
        skills, installed in one step.

        ##### Install the plugin

        Leave Claude with `/exit`:

        ```bash
        claude plugin marketplace add anthropics/knowledge-work-plugins
        claude plugin install bio-research@knowledge-work-plugins
        claude plugin details bio-research
        ```

        `details` lists what you just let in: the servers, the skills, and how many tokens they
        add to **every** session. Then start `claude`, type `/mcp` and look at the list.

        - [ ] Which servers are connected, and which need a login? (BioRender, Wiley, Synapse
              and Owkin need accounts; we don't use them.)
        - [ ] `pubmed` is there twice now: yours from Part 2 and the plugin's. Remove yours with
              `claude mcp remove pubmed` after this session, or keep it; both work.
        - [ ] Type `/context`: how much of the context do the MCP tools take before you asked
              anything?

        ##### From a gene to a drug to its trials

        > For pyruvate kinase deficiency: which genes does Open Targets associate most strongly
        > with it (top 5, scores, and the disease ID you used)? For the top gene, which drugs act on
        > it according to ChEMBL (mechanism, highest phase, year of approval)? Which clinical
        > trials test that drug in haemolytic anaemias (NCT number, phase, status)? Write
        > targets.md, with the database and ID behind every row.

        Allow the tools when Claude asks. Press `Ctrl+O` to see the tool calls: which database
        answered which part, and with which query?

        Then check one claim per database yourself:

        - [ ] **Open Targets**: open `https://platform.opentargets.org/disease/<ID>`. Is it the
              disease you meant? The name matches several entries.
        - [ ] **ChEMBL**: open `https://www.ebi.ac.uk/chembl/explore/compound/<CHEMBL ID>`. Does
              the mechanism match?
        - [ ] **ClinicalTrials.gov**: open `https://clinicaltrials.gov/study/<NCT>`. Phase and
              status as in your table?

        ##### An empty answer

        Ask ChEMBL directly:

        > Using only the ChEMBL drug search by indication, which drugs are there for
        > "pyruvate kinase deficiency"? Show me the exact query you sent.

        Compare with `targets.md`. What does an empty result mean, and what does it not mean?

        !!! success "Checkpoint"
            `targets.md` with gene, drug and trials, each row with its database ID, and three
            claims you checked at the source.

    #### Common problems

    ??? question "`node --version` still shows an old version"
        Another Node (e.g. from Homebrew or an installer) comes first in your `PATH`. Run
        `conda deactivate && conda activate miracle` and check `which node`: it should point into
        the `miracle` environment. Node 25 from Homebrew works too.

    ??? question "`claude plugin marketplace add` fails"
        Check the network, then try again. Still failing: follow on the projector or with your
        neighbour; the PubMed server from Part 2 works without the plugin.

    ??? question "A server shows *needs authentication*"
        BioRender, Wiley, Synapse and Owkin need their own accounts. Ignore them today; Claude
        uses the servers that are connected.

    ??? question "Claude says there is no drug for the disease"
        Look at the tool calls (`Ctrl+O`). A search by disease name often finds nothing because
        the database files the drug under another term (here: *Anemia, Hemolytic, Congenital*).
        Ask it to search by the gene or the drug instead.

    #### Materials

    - Practice folder: `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/science-lab`
    - Slides (AI-assisted science I and II, Advanced):
      `Miracle-Winter-Academy/miracle-ai-assisted-science-advanced/ai_assisted_science_advanced.pdf`
    - [Claude for Life Sciences](https://www.anthropic.com/news/claude-for-life-sciences) ·
      [bio-research plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/bio-research)
    - [Claude Code: MCP](https://code.claude.com/docs/en/mcp) ·
      [Model Context Protocol](https://modelcontextprotocol.io/)
