# Insurance Markov Decision Process

> **AI-generated notice:** This README was generated with the assistance of an AI coding agent. Review and update it as the project evolves.

This repository contains a Jupyter notebook that models insurance pricing as a Markov decision process (MDP). It compares an exact value-iteration solution with a reinforcement-learning policy trained using Proximal Policy Optimization (PPO).

## Model overview

The model uses five policyholder states:

- Rejected
- New business
- Active
- Sick
- Deceased

Available actions represent charged premiums ranging from `0` to `3000`. Transition probabilities depend on the selected premium through a logistic purchase-probability function. Rewards account for collected premiums and costs associated with sickness and death.

The notebook:

- Defines the transition and reward models.
- Computes state values and optimal policies using value iteration.
- Studies how the discount factor (`gamma`) affects policies and convergence.
- Wraps the MDP as a Gymnasium environment.
- Trains PPO agents with Stable-Baselines3.
- Produces PDF plots comparing exact and learned policies.

## Repository contents

- `assuranceMDP.ipynb` — model definition, experiments, PPO training, and plotting.
- `iterations_vs_gamma.pdf` — generated value-iteration convergence plot, when present.
- Other generated plots may include:
  - `optimal_policy_vs_gamma.pdf`
  - `expected_policy_plot.pdf`
  - `state_values_plot.pdf`

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- PyTorch
- Gymnasium
- Stable-Baselines3

Install the main dependencies with:

```bash
python -m pip install jupyter numpy matplotlib torch gymnasium stable-baselines3
```

## Usage

Start Jupyter:

```bash
jupyter notebook
```

Open `assuranceMDP.ipynb` and run the cells in order. The PPO experiment trains multiple agents for 200,000 timesteps each, so its runtime depends on the available hardware.

## Notes

- The notebook contains both French and English state labels and comments.
- Several later cells depend on variables created by earlier cells.
- Generated PDF files are written to the repository root.
- The model is an experimental research implementation and should not be used directly for real insurance pricing decisions.
