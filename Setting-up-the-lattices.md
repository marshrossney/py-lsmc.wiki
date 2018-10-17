This is the **first step** towards setting up a simulation.
All of the parameters required for this step are found in `params.py` under the heading `Lattice parameters`.

## Interaction potential

`py-lsmc` is designed to work with different interaction potentials.
These enter into the Lattice-switch Monte Carlo algorithm via routines which compute the lattice energy for any given configuration of atoms.
Currently included interaction potentials are:
* The Gaussian Core potential
* The Lennard-Jones (12-6) potential

Directories containing the energy calculation routines are found in `code/interaction_pots/`.
Decide which interaction potential you want to use, and navigate to appropriate directory.

#### Configuring the Makefile
First, we need to use SWIG to build a Python module which acts as an interface to the FORTRAN routines:

In the `Makefile`, you may need to change the Fortran (`F90`) and C (`CC`) compilers if you're not using gfortran and gcc.
You probably do need to change the two paths which are the third and fourth entries on `CFLAGS`; these must point to the location of your `Python.h` and `arrayobject.h` header files, respectively. 

When these are set correctly, execute
```
make clean
make
```
This should produce a file called `energy.py` - our Python module.

#### Telling Python where to look
Go back to `code/` and open `params.py`.
Scroll down to heading "File names and paths" and set the last string in `path_to_pot` to the name of the directory containing the energy calculation routines.
Now, whenever a Python script imports `params.py`, this path will be added to the list of places to look when importing additional modules such `energy.py` (hence, `params.py` must be imported first).

## Setting up the lattices

Now return to `\code` and open `params.py`.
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

To increase the amount of overlap (number of configurations where the two lattices have comparable energies), throughout the simulations we are going to shift the energy of *beta* such that, when every atom is exactly on its lattice site, both lattices have the same energy.

1. Making sure `adjust` and `E_ideal` aren't blank, run 
`python check_params.py calibrate`.
2. If a message appears telling you to set `E_ideal` or `adjust`, copy and paste the value provided into `params.py`, then run the checking script again.

***

You should now be ready to move onto [setting up a domain](https://github.com/marshrossney/py-lsmc/wiki/Setting-up-a-domain).
