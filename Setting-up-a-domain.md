This is the **second step** towards setting up a simulation.
Make sure you've correctly [set up the lattices](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-the-lattices) before moving onto this step.

## Finding the domain limits

To find appropriate domain limits, we're going to run a non-switching Boltzmann-weighted simulation in the potential well of each lattice.
The limits **will depend on the simulation temperature and step size**, the latter of which should ideally be tuned so that 50% of moves are accepted.

* May need to make etc

1. Choose a temperature `B` for the simulation.
2. Make a guess at a step size `dr_max` which will result in 50% of moves being accepted.
3. Set `sweeps_dF` to something reasonably small (e.g. 10,000).
4. Run `./run.sh` and note the percentage of accepted moves. Repeat steps 2-4 until 50% of moves are accepted.
5. Increase `sweeps_dF` to something which results in a smooth histogram with well-sampled wings (e.g. 100,000).
6. Run `./run.sh` and note the resulting limits.

## Setting up subdomains

1. Specify the number of subdomains `Ns` to split the domain into.
2. Set `boundaries` to be a tuple of size `Ns`+1, specifying the desired subdomain boundaries in ascending order, with the first and last elements of the tuple corresponding to the limits found previously.
3. Set `bins` to be a tuple of size `Ns`, specifying the number of bins for each subdomain.
4. Set `TRAP = True`\*, so that each simulation is trapped in a single subdomain.

\* `TRAP = True` is required for Wang-Landau simulations.
These instructions assume that you've not yet built a set of weights for this set of parameters.

Note that:
* Generally, fewer, thicker bins take less time to converge, but that
* When using discrete weights (see [next section](https://github.com/marshrossney/py-lsmc/wiki/Building-the-weights/_edit)), sufficiently thin bins are required over the middle subdomain (containing mu = 0), or the simulation fails to overcome the large energy gradients.
* There is a script in `assorted_extras/` which suggests a suitable set of boundaries, which can be copied and pasted into `params.py`.

There are a couple of additional constraints on how thin bins can be, but which require [additional simulations](https://github.com/marshrossney/py-lsmc/wiki/Simulation-dynamics) to check.
These are things to worry about once familiar with the code and when trying to get exceptional results.
* The size of attempted moves out of the subdomain should be less than the bin width for the reflective boundary condition to be valid. 
* The transition matrix algorithm sets a lower limit on bin width - they need to be much thicker than the average step size. This is because, *within* each bin, microstates need to be sampled with canonical probabilities.

***

Run
```
python check_params.py domain
```
to check that the domain setup has been successful.

You should now be ready to move onto [building a set of weights](https://github.com/marshrossney/py-lsmc/wiki/Building-the-weights).
