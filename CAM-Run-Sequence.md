![Under Construction](under_construction.jpg)

## CAM Initialization Sequence

These steps are done once at run start up. Each step documents the information created.
The order represents the runtime ordering of steps.

1. Initialize the PIO subsystem (`init_pio_subsystem`)
    - Enables PIO I/O operations
1. Store basic run information (e.g., case ID, run type) in `cam_control_mod` (`cam_ctrl_init`)
    - `caseid`: The case name
    - `initial_run`: `.true.` if this is an initial run
    - `restart_run`: `.true.` if this is a restart run
    - `branch_run`: `.true.` if this is a branch run
    - `aqua_planet`: `.true.` if this is an aqua_planet run
    - `brnch_retain_casename`: `.true. if this is a branch run and the branch case name should be reused.
1. Set orbital parameters (`cam_ctrl_set_orbit`)
1. Initialize the CAM time manager (`timemgr_init`)
1. Read all namelists for this run (`read_namelist`)
1. Set the runtime object (`cam_set_runtime_opts`, called from `read_namelist`)<br/>Object contains:
    - Name of physics suite to run
    - Name of chemistry suite to run (always contained in physics?)
    - WACCM-X option (if any, needed by dycore)
    - Gravity wave options (needed by dycore)
1. Register constituents (`cam_ccpp_register_constituents`)
    - Database of all constituents
    - Set up advected species information
1. Open initial data and topography files (`cam_initfiles_open`)
1. Initialize model grids (`model_grid_init`)

## CAM Run Sequence
