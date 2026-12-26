# Paper Collection in Computer Science

This repository is dedicated to summarizing and organizing research papers across the field of computer science with focus on what is currently relevant for my work and interest.

The goal is to create a personal, structured knowledge base where each entry includes:

- A summary of the paper’s main contributions
- Publication metadata (authors, year, venue, publisher)
- Key insights and discussion points

> 🧭 This setup is inspired by [How to Organize your Data Science Articles with GitHub](https://towardsdatascience.com/how-to-organize-your-data-science-articles-with-github-b5b9427dad37) but adapted for academic research tracking.

## Repository Setup

### Viewing the Summaries

All paper summaries are located in the `/papers` directory and displayed on a GitHub Pages site as a searchable table.
Each summary file follows the structure of `papers/_example.md`.

### Adding a New Paper

1. **Open Issues**: Interesting papers yet to be read appear as open issues following a template. Issues are for papers only.
2. **After Reading**: Write a note in the `/papers` directory (on the dev branch).
   - **Quick note** (`papers/_example-quick.md`): claim, doubt, and so what. This is the default.
   - **Full note** (`papers/_example.md`): for papers that are central to one of my questions.
3. **Open a Pull Request**: Reference the issue using #issue_number. A GitHub Action copies the issue labels to the PR.
4. **GitHub Actions**: When merged, a workflow regenerates the website index automatically.

Proposals and specifications (such as OTEPs or in-toto enhancements) don't get their own issues. They are linked from the paper they relate to, under *In practice*.

## Label System

Labels are for finding and prioritising papers. Year and venue are fields in the issue and the note, not labels.

### 1. Topic 🟥

What the paper is about. One to three per paper.

e.g. `observability` · `tracing` · `monitoring` · `logging` · `reliability` · `security` · `supply chain` · `ci/cd` · `distributed systems` · `cloud native` · `storage systems` · `generative AI`, ...

### 2. Item Type 🟩

How and where the paper was published, and so how much checking it has been through. One per paper.

| Type | Description |
| --- | --- |
| Journal Article | Peer-reviewed research published in a scientific journal. |
| Conference Paper | Peer-reviewed research presented at a scientific conference. |
| Workshop Paper | Preliminary or specialized research, usually shorter than a conference paper. |
| Preprint / Technical Report | Research not yet peer-reviewed, often shared on arXiv or ResearchGate. |
| White Paper / Industry Report | Practitioner-oriented document outlining applied research or a technology proposal. |
| Thesis / Dissertation	| Academic research submitted for a degree. |

### 3. Research Type 🟦

What kind of contribution it makes, and so which question to ask when reviewing it. One per paper.

| Type | Description | Question to ask |
| --- | --- | --- |
| Theoretical | Models, frameworks or formal proofs without direct experimentation | Do the assumptions hold in real systems? |
| Empirical / Case Study | Observation, measurement, experimentation or data collection | Who or what was measured, and does it generalise? |
| Design / Tool | Proposes a new system, method or tool and evaluates it | Is it compared fairly with the alternatives? |
| Conceptual / Position | Argues a viewpoint or introduces an idea without empirical data | What evidence would change this view? |
| Survey / Review | Synthesizes and compares existing research | What was left out, and which gaps are still open? |

## Disclaimer

This repository is licensed under the [MIT License](LICENSE). All original conference talks, videos and links referenced in this repository are the intellectual property of their respective authors, speakers, and organizations. The summaries and "Key Takeaways" provided are my personal study notes and interpretations. They are intended for educational and research purposes under "Fair Use" principles. This repository does not host or redistribute original copyrighted files (video files).
