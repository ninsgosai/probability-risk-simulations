# Probability and Risk Simulations

Simulations for coins, dice, conditional probability, a discrete distribution, an exponential sample, and the central limit theorem. Random seed 42 is fixed in the notebook, and the outputs are saved in `probability_simulations.ipynb`.

## Measured results

- 10,000 coin tosses: heads 0.4984, tails 0.5016.
- 10,000 rolls of two dice: a sum of 7 occurred with probability 0.157. The exact value is 1/6.
- At least one 6 in 10 rolls, over 10,000 trials: estimate 0.8401. The exact value is about 0.8385.
- A bag with 5 red, 7 green, and 8 blue balls, drawn with replacement 1,000 times: the estimated chance of red after blue is 0.2519. The theoretical value is 0.25. Both sides of Bayes' theorem match on the counted pairs.
- A discrete sample of 1,000 values from P(1)=0.25, P(2)=0.35, P(3)=0.40 has mean 2.118, variance 0.642, and standard deviation 0.801. The theoretical mean is 2.15.
- 2,000 exponential draws with mean 5 have sample mean 5.019.
- 1,000 means of 30 uniform draws center at 0.501, with standard deviation 0.053.

## Technology stack

- Python 3
- NumPy
- Matplotlib

## Run

```bash
pip install numpy matplotlib
```

Open `probability_simulations.ipynb` and run all cells.
