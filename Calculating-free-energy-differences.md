This step assumes you've already got a set of weights which were generated under the same conditions that will be used for the free energy difference calculation.
If this isn't the case, please go away and [build some weights](https://github.com/marshrossney/py-lsmc/wiki/Building-the-weights).

## Using the weights to estimate the Free energy difference

Because the weights are simply the logarithm of the joint probability distribution, the weights we've just constructed provide a half-decent estimate of the Free energy difference.

To do this calculation for a set of (joined) weights in the file `weights_file`, run
```
python calc_dF.py weights_file
```

There is also a script in `code/convergence_wl/` which will do this for all Wang-Landau `F` values.
This is a nice alternative way of visualising the Wang-Landau convergence.

If the transition matrix algorithm was used, it would have performed this calculation after each iteration, saving the results to `deltaF_TM.out`.
These results can be plotted by running
```
python convergence_dF.py plot window deltaF_file
```
where `window` is the size of the window in which data is averaged, and `deltaF_file` contains the data.

However, to get truly precise measurements we should run a simulation which uses a fixed set of weights to construct a histogram of visits to each bin.

## Setting up a multicanonical (fixed-weights) simulation

1. Set `params_weights_file` to the name (again, omitting the `_sX`) of the file containing the weights.
2. Set `algorithm = 'multicanonical'`.
3. Choose the number of sweeps between successive free energy difference calculations by setting `sweeps_dF`.
4. Set `iterations` to the number of iterations (of `sweeps_dF` sweeps) to run for, or set it to -1 to instruct the simulation to run until the standard deviation of the last `window` iterations is less than `stdev_converged`.

## Utilising multiple processors

There is now a choice of whether to restrict simulations to a single subdomain (`TRAP = True`), or to allow each simulation to access the entire domain (`TRAP = False`).
Though the latter does away with overlap regions, it is generally accepted that, if applied sensibly, the former is the superior strategy.

For global simulations, the `params_weights_file` should point to the full file name of a global weights file - the file produced by `join_subdoms.py`.

## Running the simulation

Simply execute
```
./run.sh
```
Information will be printed after each iteration of `sweeps_dF` is complete.

## Plotting the results

The resulting joint probability distribution, from which the free energy difference is calculated, will be an 'unfolded' histogram.
Plot the probability distribution with
```
python plot_binned.py h unfolded_hist_file
```
where `unfolded_hist_file` is the file name.

Plot the series of free energy difference evaluations with
```
python convergence_dF.py plot
```

## Restarting from previous data

This is extremely simple since the Python code is designed to be executed within a bash loop, with all input and output files sorting themselves out automatically.
So simply executing `run_parallel` will restart the simulation using the outputs of the previous simulation as inputs (ignoring any input weights, histogram or Cmat files specified in `params.py`).
