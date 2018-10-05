### Interaction potential

### Setting up the lattices
The relevant parameters in `params.py` are
* *(int)* `Natoms`: number of atoms per lattice.
* *(float)* `density`: density of atoms.
* *(string)* `alpha_type` and `beta_type`: lattice types, e.g. 'fcc', 'bcc'.
* *(tuple)* `alpha_vec` and `beta_vec`: supercell vectors (multiples of the unit cell).
* *(float)* `alpha_a` and `beta_a`: lattice constants.

Note that:
* Available lattice types depend on the interaction potential being used.

Need to be chosen to that Natoms and density works out

Adjust and E_ideal
