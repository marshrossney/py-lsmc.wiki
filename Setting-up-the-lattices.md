This is the **first step** towards setting up a simulation.
All of the parameters required for this step are found in `params.py` under the heading `Lattice parameters`.

### Interaction potential

Currently the Gaussian Core Model is the only supported interaction potential.

### Setting up the lattices

1. Decide on a lattice type ('fcc', 'bcc') for or the two lattices by setting `alpha_type` and `beta_type`.
2. The lattice vectors `alpha_vec` and `beta_vec` must be set so that both lattices contain exactly `Natoms` atoms.
3. The lattice constants `alpha_a` and `beta_a` must be set so that both lattices have exactly `density` of atoms.

Finally, run 
```
python check_params.py lattice
```
to check that the choices of parameters are compatible.

Note that:
* Available lattice types depend on the interaction potential being used.
* The example `params.py` files found in the `input_files/` folder are a good source of reference when it comes to selecting compatible parameters. 

## Equalising the lattice energies

To increase the amount of overlap (number of configurations where the two lattices have comparable energies), throughout the simulations we are going to shift the energy of *beta* by the difference between 'lattice energies' - i.e...

1. Making sure `adjust` and `E_ideal` aren't blank, run 
`python check_params.py calibrate`.
2. If a message appears telling you to set `E_ideal` or `adjust`, copy and paste the value provided into `params.py`, then run the checking script again.

***

You should now be ready to move onto [setting up a domain](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-a-domain).
