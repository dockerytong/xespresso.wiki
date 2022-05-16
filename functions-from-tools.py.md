# tools 
## functions for getting information
1. get_nbnd funtion
2. grep_valence_configuration function

Given a UPF pseudopotential file, find the valence configuration.

##  functions for building things
1. merge_slab function

merge two slabs

2.  qeinp function

simple pw.x input template generation function, if `edir` set to **True**, a dipole correction was also added.

3. dipole_correction function

function for setting up dipole correction (default to z axis), can be used easily with the `qeinp` function.

4. fix_layer function

fix layers of Atoms object follow parameter **n** (two element array, layer 1 to layer x).

## other tools

1. summary function

summary calculation as pandas DataFrame.
