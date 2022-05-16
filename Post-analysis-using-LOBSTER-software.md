Generate input file, run analysis, and plot results of `LOBSTER` software was supported in the COHP class.

> see example 10 for the analysis of CO bond using this class

1. create a COHP object for analysis

   * `directory`: same as scf calculation
   * `prefix`: same as scf calculation
   * `indexs`: an array given the bond of interest, `[[1,2],[3,4]]` indicate two bonds of interest.
   * `command`: path of `LOBSTER`
   * other parameters of `LOBSTER` can also be set, such as  Energetic window **[COHPstartEnergy, COHPendEnergy]**

2. run the calculation with `LOBSTER` software

    * set `cpu` threads used, default to 1
    * can also generat input file for manual running, using the `write_input` function

3. read the results back to COHP object

    * `read_cohp`: read COOP, COHP, and COBI data for plotting
    * `read_icohp`: read ICOOP, ICOHP, ICOBI data for compare

4. plot the results

    * `plot_coop`
    * `plot_cohp`
    * `plot_cobi`