Make sure you've completed the [initial setup](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-the-lattices) steps before you move onto running a weights-building simulation.

*py-lsmc* includes two algorithms for building weights: the Wang-Landau algorithm and the Transition Matrix algorithm.
Both have their merits and drawbacks, which are discussed in this paper I've still not published.
The upshot is, although the Transition Matrix can be faster, it's implementation requires more care, whereas the Wang-Landau method is fairly robust and as such is recommended to begin with.

## Setting up a Wang-Landau simulation

1. Set `algorithm = 'wang_landau'`.
2. Choose `F_min` based on how well-converged you want the weights.\*
3. Set `save_all_F = True`: this saves the weights after each iteration, which is useful for seeing how quickly they become smooth.
4. Setting `use_interpolated_weights = True` is recommended, since it leads to improved mobility where there are large free energy gradients.

Note that:
* It's unlikely that you'll want to change the other parameters under the 'Wang-Landau parameters' heading.
* For step 2, I tend to go for 1.0000001 if the weights are to be used by a fixed-weights simulation, but you can get away with less-converged weights (maybe 1.0001) with the transition matrix method.

## Setting up a Transition Matrix simulation

1. Set `algorithm = 'transition'`.
2. Set `sweeps_refresh`. This should be small for the initial few iterations, but larger later on since updating the weights violates detailed balance.\*
3. Choose the number of sweeps for each iteration by setting `sweeps_dF`. This is the frequency at which, if applicable, data from different processes will be combined. An estimate for the Free energy difference will also be recorded.
4. Set `iterations` to the number of iterations (of `sweeps_dF` sweeps) to run for.\*\*

\* This can be achieved by adding a few lines to `run.sh`; for example, by using `sed` to change `sweeps_dF` at a specific iteration.

\*\* Unfortunately, I have yet to develop a suitable 'stopping' criteria for transition matrix simulations.

The Wang-Landau algorithm, particularly when used with interpolated weights, responds more quickly to free energy gradients in the initial stages of a simulation.
Therefore it can be a good idea, particularly with larger systems where the Free energy barrier is steeper, to first run a short Wang-Landau simulation to quickly get a rough set of weights, which will help the transition matrix simulation to explore the whole domain more quickly.

For this to work, we need to stop the simulation from updating its weights too early:
Set `iterations = 1`, `sweeps_dF` to some large number (e.g. 100,000), and `sweeps_refresh` to no less than `sweeps_dF`.

Once this initial simulation has completed, we can reduce `sweeps_dF` and `sweeps_refresh`, and run for more iterations.

## Utilising multiple processors

Wang-Landau simulations in *py-lsmc* require a one-to-one mapping of processors to subdomains.
This is because the parallelisation scheme doesn't include communication between processors, which would be required if more than one simulation was involved in building the same set of weights.

5. Make sure `TRAP = True` so that each simulation operates in a single subdomain (required).
6.Set the value of `Np` equal to `Ns` (though don't write `Ns = Np` since this confuses the run script).

With transition matrix, there a choice of whether to restrict simulations to a single subdomain (`TRAP = True`), or to allow each simulation to access the entire domain (`TRAP = False`).
Though the latter does away with overlap regions, it is generally accepted that, if applied sensibly, the former is the superior strategy.

5. Setting `TRAP = True` is recommended for large systems.
6. Choose the number of processors `Np` to use. This may be greater than `Ns`.


## Running the simulation

All that is left to do is to execute
```
./run.sh
```
You may need to first make it into an executable script using
```
chmod +x ./run.sh
```
Unfortunately, for Wang-Landau simulations, information will only start appearing in the terminal window after simulations have converged down to the lowest `F` value.
However, if `save_all_F` was set to `True`, the names of the output files will give an indication of the progress of the simulations.

For transition matrix simulations, information will appear every iteration; that is, every`sweeps_dF` sweeps.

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

For Wang-Landau, all this requires is that `params_weights_file` gives the name(s)\* of the weights file(s) from which to restart, and that `F_init` is set to the square root of the final `F` that the previous simulation converged to.

\* Where there are multiple subdomains, this string should omit the `'_sX'` in the weights file names.
For example, if there were three subdomains and corresponding weights files `weights_WL_s1.out`, `weights_WL_s2.out` and `weights_WL_s3.out`, we would set `params_weights_file = 'weights_WL.out'`.

For transition matrix, just hit `./run.sh` again.

***

Finally we can start thinking about calculating the [free energy difference](https://github.com/marshrossney/py-lsmc/wiki/Calculating-free-energy-differences) between the lattices.