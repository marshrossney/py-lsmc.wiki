Make sure you've completed the [initial setup](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-the-lattices) steps before you move onto running a weights-building simulation.

Key parameters are listed in `params.py` under the heading *Wang-Landau parameters*.

We might alter `F_min` depending on how well we want the weights to be converged.
If the weights are intended for initialising a transition matrix simulation, this needn't be smaller than about 1.0001.



### Weighting strategy

At this point we need to decide whether our weighting function is going to be discrete or continuous.
That is, should the simulation use the same weight for all samples in a given bin, or should it interpolate between the weights of adjacent bins to pick out a specific weight for each sample.

As this paper shows, a interpolating the weights between bins leads to improved mobility and hence better sampling efficiency.
However, the transition matrix algorithm is incompatible with this strategy, so if the weights are intended for starting off a TM simulation, set `use_interpolated_weights = False`.

### Parallelisation

For Wang-Landau simulations utilising multiple processors, there needs to be a one-to-one mapping of processors to subdomains.
This is because the parallelisation scheme doesn't include communication between processors, which would be required if more than one simulation was involved in building the same set of weights.
Set the value of `Np` equal to `Ns` (though don't write `Ns = Np` since this confuses the run script), and set `TRAP = True`.