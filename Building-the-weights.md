Make sure you've completed the [initial setup](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-the-lattices) steps before you move onto running a weights-building simulation.

*py-lsmc* includes two algorithms for building weights: the Wang-Landau algorithm and the Transition Matrix algorithm.
Both have their merits and drawbacks, which are discussed in this paper I've still not published.

## Setting up a Wang-Landau simulation

1. Set `algorithm = 'wang_landau'`.
2. Make sure `TRAP = True` so that each simulation operates in a single subdomain.
3. Choose `F_min` based on how well-converged you want the weights.
4. Set `save_all_F = True`: this saves the weights after each iteration, which is useful for seeing how quickly they become smooth.

Note that:
* It's unlikely that you'll want to change the other parameters under the 'Wang-Landau parameters' heading.
* For step 2, I tend to go for 1.0000001 if the weights are to be used by a fixed-weights simulation, but you can get away with less-converged weights (maybe 1.0001) with the transition matrix method.

## Choosing a weighting strategy

At this point you'll need to decide whether the weighting function is going to be discrete or continuous.
That is, should the simulation use the same weight for all samples in a given bin, or should it interpolate between the weights of adjacent bins to pick out a specific weight for each sample.

As a paper which I haven't published yet shows, interpolating the weights between bins leads to improved mobility and hence better sampling efficiency.
However, the transition matrix algorithm is incompatible with this strategy, so if the weights are intended for starting off a TM simulation, set `use_interpolated_weights = False`.

Note that:
* As previously mentioned, when using discrete weights, sufficiently thin bins are required over the middle subdomains (close to mu = 0), or the simulation fails to overcome the steep Free energy gradient.

## Utilising multiple processors

Wang-Landau simulations in *py-lsmc* require a one-to-one mapping of processors to subdomains.
This is because the parallelisation scheme doesn't include communication between processors, which would be required if more than one simulation was involved in building the same set of weights.
Set the value of `Np` equal to `Ns` (though don't write `Ns = Np` since this confuses the run script), and make sure `TRAP = True`.

## Running the simulation

All that is left to do is to execute
```
./run.sh
```
You may need to first make it into an executable script using
```
chmod +x ./run.sh
```
Unfortunately, information will only start appearing in the terminal window after simulations have converged down to the lowest `F` value.
However, if `save_all_F` was set to `True`, the names of the output files will give an indication of the progress of the simulations.

## Plotting the results

To plot the weights for the whole domain, simply run
```
python plot_binned.py w weights_file
```
where `weights_file` is the appropriate file name.
To plot a single subdomain, the subdomain index must be provided as a third argument.
For example:
```
python plot_binned.py w weights_WL_s1.out 1
```
would plot the data in `weights_WL_s1.out` on an axis corresponding to subdomain 1.

Plotting a histogram is done in a similar manner, with the only difference being the replacement of the first argument `w` with `h`.

## Manually joining data from different subdomains

To join data from different subdomains, we need to run
```
python join_subdoms.py w weights_file_stem
```
where `weights_file_stem` is everything preceding `_sX.out` in the file names (where `X` is the subdomain index).
For example, to join the data from three subdomains with file names `weights_in_prog_s1.out`, `weights_in_prog_s2.out` and `weights_in_prog_s3.out`, we'd run
```
python join_subdoms.py w weights_in_prog
``` 

## Restarting from previous data

All this requires is that `params_weights_file` gives the name(s)\* of the weights file(s) from which to restart, and that `F_init` is set to the square root of the final `F` that the previous simulation converged to.

\* Where there are multiple subdomains, this string should omit the `'_sX'` in the weights file names.
For example, if there were three subdomains and corresponding weights files `weights_WL_s1.out`, `weights_WL_s2.out` and `weights_WL_s3.out`, we would set `params_weights_file = 'weights_WL.out'`.

***

Finally we can start running simulations to calculate the [free energy difference](https://github.com/marshrossney/py-lsmc/wiki/Calculating-free-energy-differences) between the lattices.