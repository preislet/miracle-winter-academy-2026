# Single-cell practical

<div class="session-meta" markdown>
:material-calendar: Thursday 3 Dec, 15:10–17:00
:material-account-group: <span class="pill all">All participants</span>
:material-laptop: Practical

:material-human-male-board: Jan Stuchlý, Tomáš Preisler
</div>

The final applied exercise of the week, for everyone together. You analyse **mass cytometry
(CyTOF) data of human B-cell development** with an AI agent, combining everything from the week:
the review loop with Git, reading code, instructing agents, critical evaluation, and statistics.
It follows the lecture *Computational analysis of single-cell and flow data*.

!!! info "Before this session"
    [Claude Code](../prerequisites/claude-tools.md), and a way to read FCS files in the language
    you prefer:

    - **R:** flowCore from Bioconductor (BiocManager is already installed from the
      [R prerequisites](../prerequisites/r-rstudio.md)):

        ```r
        BiocManager::install("flowCore")
        ```

    - **Python:** FlowKit, readfcs or FlowIO in the `miracle` environment:

        ```bash
        conda activate miracle
        pip install flowkit
        ```

## Get started

- [ ] **Copy the practical** into your `~/miracle-academy` folder. The `git pull` downloads the
    data (about 140 MB), so start it right away:

    ```bash
    cd ~/training-materials && git pull
    cp -r ~/training-materials/Miracle-Winter-Academy/miracle-single-cell-practical ~/miracle-academy/
    ```

- [ ] **Make it a Git repository** so you can review every change the agent makes:

    ```bash
    cd ~/miracle-academy/miracle-single-cell-practical
    git init && git add README.md && git commit -m "Start"
    ```

- [ ] **Read one file** to check that everything works. In R:

    ```r
    library(flowCore)
    ff <- read.FCS("data/sample_01_BC.fcs", transformation = FALSE, truncate_max_range = FALSE)
    x  <- exprs(ff)                   # cells x channels, raw counts
    ch <- pData(parameters(ff))       # name = $PnN (metal), desc = $PnS (marker)
    colnames(x) <- ch$desc
    ```

- [ ] **Start Claude Code** in this folder and let it read `README.md` first: it describes the
    files and every channel.

## The data

13 FCS files, `data/sample_XX_<tissue>.fcs`: 7 bone marrow (`BM`), 3 peripheral blood (`PB`) and
3 buffy coat (`BC`), with 6 000 to 178 000 cells each. Only the tissue is given; the file numbers
are random.

- Most samples were **enriched for B cells** before staining (RosetteSep, which removes the other
  cells); some were not.
- Values are **raw ion counts**. Nothing has been transformed or normalised.
- Every file has the same **64 channels** in the same order. The marker is in `$PnS` (e.g.
  `148Nd_CD34`), the metal in `$PnN` (e.g. `Nd148Di`); `i_` means an intracellular stain.
- Cells are shuffled, so the `Time` channel is unusable.
- Two instruments (Helios, CyTOF XT): DNA and cisplatin levels differ between files, so one fixed
  gate would cut whole samples.

| Channels | Markers |
|---|---|
| B-cell development | CD34, TdT, CD10, CD19, PAX5, CD79a, CD20, CD22, CD24, CD38, CD27 |
| Immunoglobulins and more | IgM (surface and intracellular), IgD, kappa, lambda, CD9, CD25, CD44, CD73, CXCR4, CXCR5, HLA-DR |
| Cell state | Ki-67, BCL-2, cleaved PARP, caspase-3, caspase-7, Annexin V (`165Ho_Biotin`) |
| Barcodes (mark the sample, not the cell type) | CD45 (89Y, 110Cd, 113In), HLA-I (106Cd, 116Cd, 175Lu) |
| Quality control | DNA (191Ir, 193Ir), cisplatin (198Pt, dead cells), `Event_length` (doublets), beads (140Ce) |
| No usable signal | CD135 (156Gd); CD127 (149Sm) only weak; unlabelled channels are empty or background |

The full channel description is in the `README.md` of the practical.

## What we will do

Work with the agent, and use the review loop from Monday: **commit → let the agent work → read the
diff → keep or revert.** Ask the agent to justify its choices, and check them yourself.

1. **Read the files** and the channel table; match markers to channels.
2. **Gate each file on its own** (DNA, `Event_length`, cisplatin) before you compare files.
   Look at the plots: did the gate keep the cells you wanted?
3. **Choose the channels** for the analysis. Leave barcodes, quality-control and background
   channels out of clustering. Decide how to transform the raw counts.
4. **Find the populations:** cluster the cells and identify the stages of B-cell development
   from the markers.
5. **Compare the tissues:** what differs between bone marrow, peripheral blood and buffy coat,
   and what could be an effect of enrichment or of the instrument?
6. **Find the patients:** tell healthy donors from patients (if there are any) and suggest a
   diagnosis.
7. **Report:** figures, the share of each population per sample, and a short methods paragraph.

## Materials

- Slides: [`Single_cell_practical_CyTOF_data_JS.pdf`](https://github.com/rse-cuni/training-materials/blob/main/Miracle-Winter-Academy/miracle-single-cell-practical/slides/Single_cell_practical_CyTOF_data_JS.pdf)
- Slides after the practical (extended): [`Single_cell_practical_CyTOF_data_extended_JS.pdf`](https://github.com/rse-cuni/training-materials/blob/main/Miracle-Winter-Academy/miracle-single-cell-practical/slides/after_the_practical/Single_cell_practical_CyTOF_data_extended_JS.pdf)
- Data and README: [`miracle-single-cell-practical`](https://github.com/rse-cuni/training-materials/tree/main/Miracle-Winter-Academy/miracle-single-cell-practical)
  in the course materials repository
