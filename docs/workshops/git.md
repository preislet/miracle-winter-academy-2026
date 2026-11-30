# Version control with Git

<div class="session-meta" markdown>
:material-calendar: Monday 30 Nov, 13:45–15:15
:material-account-group: <span class="pill basic">Basic</span> <span class="pill advanced">Advanced</span> (parallel rooms)
:material-laptop: Practical

:material-human-male-board: <span class="pill basic">Basic</span> Luděk Svoboda, Sára Veselá &nbsp;&nbsp; <span class="pill advanced">Advanced</span> Tomáš Preisler, Jan Stuchlý
</div>

!!! abstract "Draft, to be confirmed by instructors"

When an AI agent edits your code, you need to see *exactly* what it changed and be able to undo
it. Git gives you that. This session builds the **review loop** used for the rest of the week:

> **commit → let the agent work → read the diff → keep or revert**

!!! info "Before this session"
    [Git installed and configured](../prerequisites/git.md) in your
    [course account](../prerequisites/separate-account.md), and a GitHub account.
    No GitHub login in the terminal; we set that up together (see below).

=== "Basic"

    ### Learning goals

    - Explain what a repository, a commit and a diff are
    - Record changes with `git add` and `git commit`, and inspect history with `git log`
    - Read a diff and decide whether a change is acceptable
    - Undo changes safely: discard uncommitted edits, revert a commit
    - Create and switch branches to try things without risk

    ### What we will do

    1. **Why version control?** The `analysis_final_v3_REALLY_final.R` problem.
    2. **Your first repository.** `git init` a small R project, check `git status`, make the
       first commit.
    3. **Change → diff → commit.** Edit a script in RStudio, read `git diff`, commit with a
       meaningful message. Also use RStudio's Git pane for the same steps.
    4. **Undo.** Break something on purpose, then recover with `git restore` and `git revert`.
    5. **Branches.** Try an experimental change on a branch, compare it, merge or delete it.
    6. **Reviewing AI-generated changes.** Let the agent modify a script. Read its diff line by
       line, decide what to keep, and revert the rest.
    7. **Push to GitHub.** Create an Academy repository on github.com, connect to it with a
       [limited access token](#connecting-to-github-safely) and push your work.

    ### Materials

    - *Exercise repository: to be added*
    - *Slides: to be added*

=== "Advanced"

    ### Learning goals

    - Review a pull request prepared by an AI agent, and know what to look for
    - Resolve a merge conflict and check the result with tests
    - Use `git worktree` to run several AI agents in parallel without them colliding
    - Use tests as a gate before merging, and know what they cannot catch

    ### What we will do

    All in one small R project, `cbc-report` (per-patient summaries of synthetic blood counts,
    with testthat tests), which comes with its history and four prepared branches.

    1. **Recap and set-up** (~10 min). The review loop in one slide; the project into your
       GitHub repository.
    2. **Pull requests** (~30 min). Review a pull request an agent prepared, then merge two
       colleagues' branches that change the same line.
    3. **Parallel agents** (~25 min). Two worktrees, one agent in each, two pull requests.
    4. **Tests as a gate** (~20 min). An agent's refactoring that looks fine in the diff.
    5. **Optional: continuous integration.** The tests run on GitHub for every pull request.

    ### Get started

    - [ ] **Create the empty repository and the token** as described in
        [Connecting to GitHub safely](#connecting-to-github-safely), steps 1 and 2 (including
        the *Workflows* permission).
    - [ ] **Get the project.** It comes as a Git *bundle*: a whole repository, with its
        history and branches, in one file. Replace `<you>` with your GitHub username:

        ```bash
        cd ~/miracle-academy
        curl -LO https://github.com/rse-cuni/training-materials/raw/main/Miracle-Winter-Academy/miracle-git-advanced/cbc-report.bundle
        git clone cbc-report.bundle cbc-report
        cd cbc-report
        git fetch --update-head-ok origin 'refs/heads/*:refs/heads/*'   # every branch as a local branch
        git remote remove origin
        git config --global credential.https://github.com.useHttpPath true
        git remote add origin https://github.com/<you>/miracle-academy.git
        git push -u origin main          # main first: it becomes the default branch
        git push -u origin --all         # then all the other branches
        ```

        At the first push Git asks for your login: the token goes in place of the password (see
        [step 3](#3-connect-your-project)).

    - [ ] **Check that it works:**

        ```bash
        Rscript tests/run_tests.R      # [ FAIL 0 | WARN 0 | SKIP 0 | PASS 13 ]
        Rscript scripts/report.R       # report: 18 patients, 3 with anaemia, 4 with neutropenia
        ```

    | Branch | What it is |
    |---|---|
    | `main` | the project |
    | `agent/lymphopenia` | a change prepared by an AI agent |
    | `feature/round-report` | a colleague's change |
    | `feature/units-in-names` | another colleague's change |
    | `agent/faster-summary` | an agent's refactoring |

    ??? abstract "Part 1: Review the agent's pull request"

        An agent added a new clinical flag on the branch `agent/lymphopenia`. Its message ends
        with *"All tests pass."* They do. Is it ready to merge?

        1. On github.com, in your repository: **Pull requests → New pull request**, compare
           `agent/lymphopenia` into `main`, and create it.
        2. Open **Files changed** and read every line with this checklist:
            - **Scope:** does it change only what was asked? Watch for *"while here…"*.
            - **Tests:** were existing tests changed or deleted? A red flag even when everything
              is green.
            - **New code:** does it come with its own tests?
            - **Domain:** units, thresholds, clinical definitions: things only you can judge.
            - **Message vs diff:** the commit message is a summary, not evidence.
        3. Comment on the lines that worry you (click the **+** next to a line).
        4. Finish the review with **Request changes**, then fix the branch yourself or ask the
           agent to, and review again.

        !!! success "Checkpoint"
            You can name what the agent changed besides the new flag, and why the tests still
            pass.

    ??? abstract "Part 2: Two colleagues, one line"

        `feature/round-report` and `feature/units-in-names` were written independently and both
        change the same line of `R/summary.R`.

        1. Open a pull request for each branch.
        2. Merge `feature/round-report` on GitHub.
        3. The other pull request now says *This branch has conflicts*. Resolve it locally:

            ```bash
            git switch feature/units-in-names
            git fetch origin
            git merge origin/main          # CONFLICT (content): Merge conflict in R/summary.R
            ```

        4. Open `R/summary.R`. Between `<<<<<<< HEAD` and `=======` is your branch, between
           `=======` and `>>>>>>> origin/main` what you merge in. Decide what the result should
           be (often: both intentions), and delete the three marker lines.
        5. Run the tests, then finish the merge and push:

            ```bash
            Rscript tests/run_tests.R
            git add R/summary.R
            git commit
            git push
            ```

        6. The pull request has no conflicts any more: merge it.

        Faster than expected? Create the conflict again on a new branch and let the agent resolve
        it. Then review its result like any other diff.

    ??? abstract "Part 3: Two agents at once"

        Two agents in one folder overwrite each other's files and fight over the current branch.
        A **worktree** is a second working folder of the same repository, on its own branch:
        commits are shared, files are not.

        ```bash
        git switch main && git pull
        git worktree add ../cbc-plt -b agent/thrombocytopenia
        git worktree add ../cbc-plot -b agent/hgb-plot
        git worktree list
        ```

        Open two terminals, start `claude` in `../cbc-plt` and in `../cbc-plot`, and give each its
        task:

        - *"Add a thrombocytopenia flag (platelets below 150 × 10⁹/L) with tests and a column in the
          summary."*
        - *"Add scripts/plot_hgb.R: haemoglobin over the visits, one line per patient, base R,
          saved to results/hgb.png."*

        While they work, approve their permission prompts. Then, for each branch: read the diff,
        run the tests, push (`git push -u origin <branch>`), open a pull request and merge it.
        Resolve a conflict if there is one. Clean up:

        ```bash
        git worktree remove ../cbc-plt
        git worktree remove ../cbc-plot
        ```

    ??? abstract "Part 4: Tests as a gate"

        The branch `agent/faster-summary` rewrites `summarise_patients()` *"shorter and faster"*.

        1. Read its diff (on GitHub, or `git diff main agent/faster-summary`). **Would you merge
           it?** Decide before the next step.
        2. Switch to the branch and run the tests:

            ```bash
            git switch agent/faster-summary
            Rscript tests/run_tests.R
            Rscript scripts/report.R
            ```

        3. Read the failure: which requirement does the failing test describe? Find the line
           that breaks it.
        4. Ask the agent to fix the code **without changing the tests**, run them again, then
           pull request and merge.

        !!! success "Checkpoint"
            You can explain the difference to Part 1: there the tests were green although the
            change was wrong. Tests catch what they test; review checks the tests.

    ??? abstract "Part 5 (optional): tests on every push"

        A ready GitHub Actions workflow is in `ci/tests.yml`. Switch it on:

        ```bash
        git switch main && git pull
        mkdir -p .github/workflows
        cp ci/tests.yml .github/workflows/
        git add .github
        git commit -m "Run tests on GitHub"
        git push
        ```

        Your token needs **Workflows: Read and write**. Under the *Actions* tab the run takes one
        or two minutes; from now on every pull request shows a green ✓ or a red ✗ before you
        merge.

    ### Materials

    - Slides: `Miracle-Winter-Academy/miracle-git-and-ai-assisted-coding/presentations/version_control_git_advanced.pptx`
      in the [course materials repository](https://github.com/rse-cuni/training-materials/tree/main/Miracle-Winter-Academy/miracle-git-and-ai-assisted-coding/presentations)
    - Exercise repository: [`miracle-git-advanced`](https://github.com/rse-cuni/training-materials/tree/main/Miracle-Winter-Academy/miracle-git-advanced)
      (`cbc-report.bundle`)

## Connecting to GitHub safely

We do this together during the session, so don't worry if it looks long. The AI agent works in
your course account, so we never give that account full access to GitHub. Instead your project
gets a **token**: a password that only works for **one repository** and **expires after 7 days**.

### 1. Create the repository on GitHub

1. Go to [github.com](https://github.com) and sign in.
2. Click **+** (top right) → **New repository**.
3. Repository name: `miracle-academy`. Choose **Private**.
4. Do **not** tick *Add a README*, *.gitignore* or *license*. The repository must be empty.
5. Click **Create repository**.

### 2. Create the token

1. Click your **profile picture** (top right) → **Settings**.
2. At the very bottom of the left menu: **Developer settings** → **Personal access tokens** →
   **Fine-grained tokens** → **Generate new token**.
3. Fill in:
    - **Token name:** `miracle-academy`
    - **Expiration:** change the preset 30 days to **7 days**.
    - **Repository access:** choose **Only select repositories** (the preset *Public
      repositories* is read-only and hides the repository permissions), then *Select
      repositories* → `miracle-academy`.
4. **Permissions:** a *Repositories* tab is now shown next to *Account*.
    1. Click **+ Add permissions**, type `Contents` and tick it.
    2. The new *Contents* row says **Access: Read-only**. Click it and choose
       **Read and write**.
    3. **Advanced track only:** add **Workflows** the same way, also **Read and write**, so you
       can push a GitHub Actions workflow.
    4. *Metadata: Read-only* appears by itself and is required. Add nothing else; the *Account*
       tab stays empty.
5. Click **Generate token** and **copy** it (it starts with `github_pat_`). GitHub shows it only
   once; if you lose it, simply create a new one.

### 3. Connect your project

!!! note "Advanced track"
    Your project is `~/miracle-academy/cbc-report`, and the commands are in
    [Get started](#get-started) of the Advanced tab. What follows about the token prompt applies
    to you too.

In the terminal, go to your project folder (replace the path with yours):

```bash
cd ~/miracle-academy
```

Tell Git to keep GitHub passwords **separate for each repository**, instead of one password for
all of GitHub:

```bash
git config --global credential.https://github.com.useHttpPath true
```

Add the GitHub address of the repository (use **HTTPS**, replace `<you>` with your GitHub
username) and upload your work:

```bash
git remote add origin https://github.com/<you>/miracle-academy.git
git push -u origin main
```

!!! warning "Do the first push yourself, in a terminal"
    Run this first `git push` in a terminal window (Terminal, Git Bash, or the terminal in
    Positron), **not** through the AI agent and not with `!` in Claude Code. Git has to ask you
    for the token, and only a terminal can answer. Otherwise it stops with:

    ```text
    fatal: could not read Username for 'https://github.com/<you>/miracle-academy.git': Device not configured
    ```

    Once the token is stored (macOS, Windows), later pushes work from anywhere, the agent
    included.

Git asks for your login, naming the repository. Use the **token instead of a password**:

```text
Username for 'https://github.com/<you>/miracle-academy.git': <your GitHub username>
Password for 'https://<you>@github.com/<you>/miracle-academy.git': <paste the token>
```

Nothing appears while you paste the token. That is on purpose; just press ++enter++.

=== "macOS"

    The Keychain remembers the token **for this repository only**, so the next `git push`
    won't ask again.

=== "Windows"

    Instead of the questions above, a **Git Credential Manager** window may open. Choose
    **Token** and paste it there. Do **not** choose *Sign in with your browser*: that would
    give access to all your repositories.

=== "Linux"

    Git asks for the token on every push. Keep the token at hand (for example in a password
    manager).

**After 7 days** the token expires and `git push` fails. Create a new token (step 2) and run
`git push` again; Git asks for the new one.

!!! danger "Never run `gh auth login` in the course account"
    It would give the account, and with it the agent, access to all your repositories.

## Further reading

- [Cheat sheet: Git commands](../cheatsheet.md#git)
- [Pro Git book](https://git-scm.com/book/en/v2), chapters 1–3
- [Happy Git and GitHub for the useR](https://happygitwithr.com/)
