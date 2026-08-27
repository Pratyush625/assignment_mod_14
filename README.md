# Reinforcement Learning Assignment

This project is a compact, end-to-end reinforcement learning study based on the algorithms described in the attached survey paper, [RL_paper.pdf](/E:/AI10_REVA/assignment_mod_14/RL_paper.pdf).

The notebook-first codebase is in [RL_Codebase.ipynb](/E:/AI10_REVA/assignment_mod_14/RL_Codebase.ipynb). It is executed and includes embedded outputs.

## What is implemented

- Tabular Q-learning
- SARSA
- Expected SARSA
- A custom Cliff Walking environment
- Reproducible training runs across multiple random seeds
- Learning-curve plots and summary tables

## Why this setup

The attached paper is a survey paper, so it does not provide a single experimental table to reproduce. Instead, this repository reproduces the paper's core tabular RL method, Q-learning, and extends it by comparing Q-learning with on-policy baselines on the classic Cliff Walking task.

That gives you:

- a clear method implementation
- a simple environment
- a fair reproduction baseline
- a natural extension experiment

## Project Structure

- `RL_Codebase.ipynb` - notebook-first executable codebase
- `artifacts/` - saved metrics and plots from the executed runs
- `paper_draft.md` and `presentation_outline.md` - writing deliverables

## Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Or open and run [RL_Codebase.ipynb](/E:/AI10_REVA/assignment_mod_14/RL_Codebase.ipynb) directly.

The notebook already includes executed outputs from the full experiment run and a compact demo section.

## Outputs

Results are written to the `artifacts/` directory:

- `artifacts/results/*.csv`
- `artifacts/results/*.json`
- `artifacts/plots/*.png`
- `RL_Codebase.ipynb`
- `RL_Presentation.pptx`
- `paper_draft.md`
- `presentation_outline.md`

## Example Findings

On the included full run (`--mode all --episodes 500 --seeds 5`), the main pattern was:

- Q-learning performed best in the deterministic cliff task.
- Expected SARSA was close behind and remained stable.
- SARSA was more conservative, especially when exploration or slip increased.
- Under slip noise, both Q-learning and SARSA degraded, but Q-learning still achieved the best mean evaluation return in this setup.

The generated summary table in `artifacts/results/summary.csv` contains the exact numbers for the saved run.

## Writing Deliverables

- [paper_draft.md](paper_draft.md) - IEEE-style journal draft
- [presentation_outline.md](presentation_outline.md) - slide-by-slide presentation outline

## Assignment Notes

- The project is reproducible from a clean checkout.
- The environment is self-contained, so no Gym dependency is required.
- The code is written so you can later expand it into a paper, slides, or GitHub submission.

## Reference

The attached paper surveys standard RL methods and explicitly discusses Q-learning, SARSA, DQN, policy gradients, and actor-critic methods. The implementation here follows the tabular Q-learning and SARSA updates described there and extends them with comparative experiments.
