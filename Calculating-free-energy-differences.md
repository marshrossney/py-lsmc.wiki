This step assumes you've already got a set of weights which were generated under the same conditions that will be used for the free energy difference calculation.
If this isn't the case, please go away and [build some weights](https://github.com/marshrossney/py-lsmc/wiki/Building-the-weights).

## Setting up a multicanonical (fixed-weights) simulation

1. Set `params_weights_file` to the name (again, omitting the `_sX`) of the file containing the weights.
2. Set `algorithm = 'multicanonical'`.
3. Choose the number of sweeps between successive free energy difference calculations by setting `sweeps_dF`.
4. Set `iterations` to the number of iterations (of `sweeps_dF` sweeps) to run for, or set it to -1 to instruct the simulation to run until the standard deviation of the last `window` iterations is less than `stdev_converged`.

## Setting up a transition matrix simulation

1. Provide the input weights file as described above.
2. Set `algorithm = 'transition'`.

The transition matrix algorithm can produce an estimate for the multicanonical weights on the fly, using the eigenvector of the transition matrix.
It updates this estimate every `sweeps_refresh` sweeps, and at the end of every iteration.
Initially, however, the simulation needs plenty of time to sample each bin using the Wang-Landau weights, or its own estimate for the weights will be poor and mobility will suffer.

3. Set `iterations = 1`, `sweeps_dF` to some large number (e.g. 100,000), and `sweeps_refresh` to no less than `sweeps_dF`.

Once this initial simulation has completed, we can reduce `sweeps_dF` and `sweeps_refresh`, and run for more iterations.

## Utilising multiple processors

There is now a choice of whether to restrict simulations to a single subdomain (`TRAP = True`), or to allow each simulation to access the entire domain (`TRAP = False`).
Though the latter does away with overlap regions, it is generally accepted that, if applied sensibly, the former is the superior strategy.

For global simulations, the `params_weights_file` should point to the full file name of a global weights file - the file produced by `join_subdoms.py`.

## Running the simulation

Simply execute
```
./run_parallel.sh
```
Information will be printed after each iteration of `sweeps_dF` is complete.

## Plotting the results

The resulting joint probability distribution, from which the free energy difference is calculated, will be either an 'unfolded' histogram (multicanonical) or an eigenvector (transition matrix).
Plot the probability distributions with
```
python plot_binned.py h pdist_file
```
where `pdist_file` is the file name.

Plot the series of free energy difference evaluations with
```
python convergence_dF.py plot
```

## Restarting from previous data

This is extremely simple since the Python code is designed to be executed within a bash loop, with all input and output files sorting themselves out automatically.
So simply executing `run_parallel` will restart the simulation using the outputs of the previous simulation as inputs (ignoring any input weights, histogram or Cmat files specified in `params.py`).
