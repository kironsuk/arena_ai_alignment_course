# ARENA study dashboard

**Start here** · [Neovim setup](#setup) · [0.0 Prerequisites](https://learn.arena.education/chapter0_fundamentals/00_prereqs/) · [Take notes](fundamentals/00-prerequisites/notes.md)

**Returning?** Open the [study journal](PROGRESS.md) and pick up at the latest **Next step**.

## Course progress

| Chapter checklist | Completed | Status |
| --- | ---: | --- |
| [0 · Fundamentals](fundamentals/README.md) | 0/7 | Up next |
| [1 · Transformer Interpretability](transformer-interpretability/README.md) | 0/13 | Not started |
| [2 · Reinforcement Learning](reinforcement-learning/README.md) | 0/10 | Not started |
| [3 · LLM Evaluations](llm-evaluations/README.md) | 0/5 | Not started |
| [4 · Alignment Science](alignment-science/README.md) | 0/5 | Not started |

## Study routine

1. Open a lesson from its chapter checklist. Work in that section’s `answers.py` and run the lesson’s checks.
2. In the section notes, explain one idea from memory and leave yourself a recall question.
3. Save your work and add a [journal entry](PROGRESS.md), even if you stopped mid-exercise. Link to your work and name the next exercise or failing check.
4. When a section is done, tick its checkbox. Update the chapter total and status above by hand. Review notebook outputs for secrets or large files before committing.

## Setup

**Neovim** · From the repo root, run [ARENA’s local setup](https://learn.arena.education/setup/) once. Keep the upstream materials and their Python environment in a sibling directory.

```sh
git clone --depth 1 https://github.com/ARENA-education/ARENA_materials.git ../ARENA_materials
(cd ../ARENA_materials && ./install_uv.sh --platform local)
```

For each study session, start in the repo root. Here’s the first lesson.

```sh
source ../ARENA_materials/.venv/bin/activate
cd fundamentals/00-prerequisites
nvim -O answers.py notes.md
```

Read [0.0 Prerequisites](https://learn.arena.education/chapter0_fundamentals/00_prereqs/) in your browser. In the new `answers.py` buffer, copy the lesson’s setup starting at `import arena_lib`, including `arena_lib.setup("0.0")` and the remaining imports. Add one exercise and its checks at a time.

Save with `:w`, then run `:!python answers.py`. For longer runs, use a second tmux pane in the same section directory with the environment activated. Change the directory and use the new lesson’s setup when you switch sections.

**Colab** · For inline plots or cloud GPUs, choose **Colab** on the [Fundamentals checklist](fundamentals/README.md). Save a copy in Drive and reopen that copy next time. Download your work as `exercises.ipynb` in the section folder after checking for newer local edits.

Check [system requirements](https://learn.arena.education/system-requirements/) before GPU-heavy lessons. Keep API keys in the upstream clone’s local `.env` or Colab Secrets.

[Course home](https://learn.arena.education/) · [Study planner](https://learn.arena.education/planner/)
