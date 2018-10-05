Make sure you've completed the [initial setup](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-the-lattices) steps before you move onto running a weights-building simulation.

## Setting up a Wang-Landau simulation

1. Set `algorithm = 'wang_landau'`.
2. Choose `F_min` based on how well-converged you want the weights.
3. Set `save_all_F = True`: this saves the weights after each iteration, which is useful for seeing how quickly they become smooth.

Note that:
* It's unlikely that you'll want to change the other parameters under the 'Wang-Landau parameters' heading.
* For step 2, I tend to go for 1.0000001 if the weights are to be used by a fixed-weights simulation, but you can get away with less-converged weights (maybe 1.0001) with the transition matrix method.

## Weighting strategy

At this point we need to decide whether our weighting function is going to be discrete or continuous.
That is, should the simulation use the same weight for all samples in a given bin, or should it interpolate between the weights of adjacent bins to pick out a specific weight for each sample.

As this paper shows, a interpolating the weights between bins leads to improved mobility and hence better sampling efficiency.
However, the transition matrix algorithm is incompatible with this strategy, so if the weights are intended for starting off a TM simulation, set `use_interpolated_weights = False`.

## Parallelisation

For Wang-Landau simulations utilising multiple processors, there needs to be a one-to-one mapping of processors to subdomains.
This is because the parallelisation scheme doesn't include communication between processors, which would be required if more than one simulation was involved in building the same set of weights.
Set the value of `Np` equal to `Ns` (though don't write `Ns = Np` since this confuses the run script), and set `TRAP = True`.