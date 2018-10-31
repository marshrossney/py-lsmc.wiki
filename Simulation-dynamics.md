There's a lot to be gained from measuring how the simulation moves around the domain.

To measure the simulation dynamics, set `track_dynamics = True`, then run a simulation as normal.

## Plotting the results

The resulting data can be plotted using
```
python plot_dynamics.py type
```
where `type` specifies which data to plot, and should be one of the following:
* `diff`: diffusivity (via the 'cuts' method).
* `ac`: move acceptance probabilities.
* `step`: average step sizes.
* `mini`: a fine-grained transition matrix measuring local dynamics.
* `rt`: the round trip time.

