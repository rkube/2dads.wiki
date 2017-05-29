# Running simulations
Each simulation is to be run in a separate directory. The binary does not need to be in the current working
directory, a link is sufficient.

Upon start, 2dads reads configuration from input.json. Output of the specified fields is written
in output.h5. Diagnostic output is written as plain text into various dat files.

***
Configuration

* "geometry"
    * "xleft" - float, position of left domain boundary
    * "xright" - float, position of right domain boundary
    * "ylow" - float, position of lower domain boundary
    * "yup" - float, position of upper domain boundar
    * "Nx" - int, number of cells in x-direction
    * "My" - int, number of cells in y-direction
    * "padx" - int, number of cells to pad the internal array with along x-direction. Set to 0.
    * "pady" - int, number of cells to pad the internal array with along y-direction. Set to 2.
    * "grid_type" - string. "cell" selects a cell-centered grid to be used with semi-spectral methods.
                            "vertex" selects a vertex-centered grid to be used with bi-spectral methods.
    
    * "theta_bc_left" - string, allowed values: "dirichlet", "neumann", "periodic".
    * "theta_bval_left" - float, left boundary value of theta field
    * "theta_bc_right" - string, allowed values: "dirichlet", "neumann", "periodic".
    * "theta_bval_right" - float, right boundary value of the theta field
    
    * "tau_..." - same as for theta
    * "omega_..." - same as for theta
    * "strmf_..." - same as for theta

* "integrator" - options for time integrator
    * "scheme" - string, name of time integrator. Currently only "karniadakis" is supported.
    * "level" - int, precision of time integrator. Currently only 4 is thoroughly tested. Although 2 and 3 should work as well
    * "deltat" - float, step size of time integrator
    * "tend" - float, end time for simulation
    * "hypervisc" - set hyper viscosity parameter. Not fully tested for semi-spectral methods.

* "model" - the physics model to be used. See section Physics Models
    * "rhs_theta" - string, right hand side model to be used for theta
    * "parameters_theta" - array of floats, coefficients for rhs_theta
    * "rhs_omega" - string, right hand side model to be used for omega
    * "parameters_omega" - array of floats, coefficients for rhs_omega
    * "rhs_tau" - string, right hand side model to be used for tau
    * "parameters_tau" - array of floats, coefficients for rhs_tau

* "initial" - Initial conditions for the fields. See section Initial conditions
    * "init_func_theta" - string, initial function for theta
    * "initc_theta" - array of floats - Initial conditions for init_func_theta
    * "init_func_omega" - string, initial function for omega
    * "initc_omega" - array of floats, Initial conditions for init_func_omega
    * "init_func_tau" - string, initial function for tau
    * "initc_tau" - array of floats, Initial conditions for init_func_tau

* "output" - Configuration for binary output of the fields
    * "tout" - float, Interval at which full output is written
    * "fields" - array of strings, list of fields which are written to the output file.

* "diagnostics" - Configuration for diagnostic output
    * "tdiag" - float, Interval at which diagnostics output is written
    * "routines" - array of strings, list of diagnostic routines to execute
