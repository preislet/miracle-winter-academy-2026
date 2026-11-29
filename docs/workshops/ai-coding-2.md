# AI-assisted coding II

<div class="session-meta" markdown>
:material-calendar: Tuesday 1 Dec, 15:05–16:15
:material-account-group: <span class="pill basic">Basic</span> <span class="pill advanced">Advanced</span> (parallel rooms)
:material-laptop: Practical

:material-human-male-board: <span class="pill basic">Basic</span> Luděk Svoboda, Jan Stuchlý &nbsp;&nbsp; <span class="pill advanced">Advanced</span> Tomáš Preisler, Sára Veselá
</div>

!!! abstract "Draft, to be confirmed by instructors"

A hands-on project session that builds on [AI-assisted coding I](ai-coding-1.md). You direct the
agent on a real task and use Git to keep control of every change.

=== "Basic"

    ### Learning goals

    - Work in small steps: one task, test it yourself, commit
    - Test the result like a user and check a few values by hand
    - Set verifiable goals (expected output, reference data, tests), so the agent can check its own work

    ### What we will do

    1. **Small step and test:** continue with the app from session I, one change at a time.
    2. **Verifiable goals:** ask for neutropenia grading with no yardstick, then run the
       provided tests on it and see how many fail.
    3. **Let the agent check itself:** new session, the tests are now the goal. Watch the agent run
       them, fail and fix its code until they pass. Check with `git diff` that it did not change the tests.
    4. **Move the goalposts:** change the goal (new cases, a changed rule) by updating the
       tests first, then let the agent bring the code in line again.

=== "Advanced"

    ### Improve and extend an existing tool

    #### Learning goals

    - Get to know an unfamiliar codebase quickly with an agent's help, before changing it
    - Fix a bug test-first and extend a tool *the project's way*, following its conventions
    - Review an agent's change against the project's rules, not only against "the tests pass"
    - Run two agents in parallel on separate issues

    #### What we will do

    Your project is **scpipe**: a configurable single-cell preprocessing pipeline on scanpy,
    about 1,700 lines of Python with 60 tests, a history of 16 commits by four authors, and four
    open issues. You did not write it, and neither did your agent.

    1. **Tour** (~10 min). Tests green, then let the agent explain the architecture.
    2. **Fix a bug** (~15 min). Issue #12, test first.
    3. **Add a feature** (~25 min). Issue #15, adaptive QC thresholds, then review the result
       against `CONTRIBUTING.md`.
    4. **Two agents** (if you are fast). Issues #18 and #21 in two worktrees.

    #### Get started

    In the terminal (Git Bash on Windows):

    ```bash
    cd ~/miracle-academy
    curl -LO https://github.com/rse-cuni/training-materials/raw/main/Miracle-Winter-Academy/miracle-ai-assisted-coding-II-advanced/scpipe.bundle
    git clone scpipe.bundle scpipe
    cd scpipe
    conda activate miracle
    python -m pytest            # 60 passed
    ```

    Real data are optional; the tests use synthetic data. If you did the Python session in the
    morning, copy its data, otherwise download them (about 8 MB):

    ```bash
    mkdir -p data/pbmc3k
    cp -r ~/miracle-academy/miracle-python-singlecell/data/filtered_gene_bc_matrices data/pbmc3k/
    # or: python -m scpipe fetch-example
    python -m scpipe run configs/pbmc3k.toml
    ```

    Then start `claude` in the `scpipe` folder.

    ??? abstract "Part 1: Tour"

        Before you change anything in somebody else's code, get a map. Ask the agent, and make it
        name the files:

        > *Explain the architecture of this project in at most 15 lines: entry points, data flow,
        > how steps and readers are added, where the tests are, and which conventions a change
        > must follow.*

        Then check two things yourself:

        - Open `CONTRIBUTING.md`. It is the specification for every change today: when you review
          the agent's work, you review it against this file.
        - Look at the history: `git log --oneline --decorate`. Who changed what, and when?

        !!! success "Checkpoint"
            You can say where a new step would go, which files it would touch, and what has to
            be in the commit besides the code.

    ??? abstract "Part 2: Fix a bug test-first (#12)"

        Read issue #12 in `ISSUES.md`: mouse data get 0 % mitochondrial counts although
        `mito_prefix = "mt-"` is set.

        > *Work on issue #12 from ISSUES.md. Follow CONTRIBUTING.md: make a branch, write a test
        > that fails first and show me that it fails, then fix the code and run the whole test
        > suite. Do not commit.*

        While it works, find out yourself **when** the bug came in: the reporter thinks it worked
        in 0.3.0.

        ```bash
        git log --oneline -- scpipe/steps/qc.py
        git diff v0.3.0 v0.4.0 -- scpipe/steps/qc.py
        ```

        Then review: `git diff`. Is there a test that failed before the fix? Is the fix in the
        right place, or did the agent work around the problem? Is there a CHANGELOG line? Commit
        with the message CONTRIBUTING asks for.

        !!! success "Checkpoint"
            A commit on `fix/12-...` with a test, a one-place fix and a CHANGELOG line; all
            tests pass.

    ??? abstract "Part 3: Add a feature the project's way (#15)"

        Issue #15 asks for adaptive QC thresholds: cells more than *k* median absolute deviations
        (MADs) from the median are outliers. Start from `main`:

        ```bash
        git switch main
        ```

        > *Implement issue #15 from ISSUES.md. Follow CONTRIBUTING.md: branch, tests first, then
        > the code, docs and changelog; run the whole test suite. Do not commit.*

        This takes the agent several minutes. Meanwhile, read the issue again and write down
        what you will check. Then **review the diff against CONTRIBUTING.md**, line by line:

        - Does an existing configuration still give the same result (the default)?
        - Are the thresholds that were *actually used* recorded and reported?
        - MADs on which scale, and on which side, for each metric? Does that match the issue?
        - Parameters with defaults and docstrings, `docs/steps.md`, CHANGELOG?
        - Were existing tests changed, or only new ones added?

        Run it on real data and compare with the fixed thresholds: add `method = "mad"` to the
        `filter` step in a copy of `configs/pbmc3k.toml`, run it, and read the *Filtering*
        section of `results/.../report.md`.

        !!! success "Checkpoint"
            You can say how many cells the MAD method keeps on PBMC 3k, which thresholds it
            used, and whether you would merge the agent's version as it is.

    ??? abstract "Part 4: Two agents at once (#18 and #21)"

        For the fast ones. Two independent issues, two worktrees (as in Monday's Git session),
        one agent in each:

        ```bash
        git switch main
        git worktree add ../scpipe-18 -b feature/18-count-tables
        git worktree add ../scpipe-21 -b feature/21-cell-cycle
        ```

        Start `claude` in each folder and ask it to implement its issue following
        CONTRIBUTING.md. When both are done, review each diff, run the tests in each folder,
        commit, and merge both branches into `main`. Expect a conflict in `CHANGELOG.md`: both
        added a line in the same place. Keep both.

        Before you merge, check in each worktree that **every new file is in the commit**:

        ```bash
        git status --ignored
        ```

        !!! success "Checkpoint"
            `main` with both features, all tests green, and the worktrees removed
            (`git worktree remove ../scpipe-18`).

    #### Common problems

    ??? question "`ModuleNotFoundError: No module named 'scanpy'` (or `scpipe`)"
        Activate the environment (`conda activate miracle`) and run everything from the `scpipe`
        folder itself: `python -m scpipe` and `python -m pytest` find the package there.

    ??? question "The agent changed an existing test"
        Ask it why, and to restore it (`git restore tests/...`). CONTRIBUTING: never weaken an
        existing test to make a change pass.

    ??? question "The agent wants to commit, push or install packages"
        Say no: everything needed is in the `miracle` environment, and you commit yourself after
        the review.

## Materials

- Basic: *to be added*
- Advanced: [`miracle-ai-assisted-coding-II-advanced`](https://github.com/rse-cuni/training-materials/tree/main/Miracle-Winter-Academy/miracle-ai-assisted-coding-II-advanced)
  in the course materials repository (`scpipe.bundle`)
