# CCPP Standard Name Library
#### Table of Contents
* [dimensions](#dimensions)
* [constants](#constants)
* [coordinates](#coordinates)
* [state_variables](#state_variables)
* [diagnostics](#diagnostics)
* [constituents](#constituents)
* [standard_variables](#standard_variables)

## dimensions
Dimension standard names may come in sets of six related standard names for each dimension:
```
[dim_name]_dimension -- The full dimension size
[dim_name]_loop_extent -- Size of dim for current call
[dim_name]_begin - Start index for dimension
[dim_name]_end - End index for dimension
[dim_name]_index - Single index for dimension
[dim_name]_selection - Array of selected indices for dimension
```
Note that the cap generator may substitute among standard names in this category in order to properly call suite parts and individual schemes. In the substitutions below, the name on the left is the standard_name in the dimensions field of the caller while the name(s) on the right is (are) the standard name(s) of the callee (in the form used in the subroutine call).
```
[dim_name]_dimension ==> 1:[dim_name]_loop_extent
[dim_name]_loop_extent ==> 1:[dim_name]_loop_extent
[dim_name]_begin:[dim_name]_end ==> 1:[dim_name]_loop_extent
[dim_name]_begin:[dim_name]_end ==> 1:[dim_name]_dimension
```
Also note that horizontal_dimension should be used in xxx_[timestep_]init and xxx_[timestep_]final routines but not in xxx_run routines.
Currently, the only dimension which supports all six dimension types is horizontal_dimension. This and other supported dimension standard names are listed below.
* `horizontal_dimension`: Size horizontal dimension
    * `integer`: units = count
* `vertical_layer_dimension`: number of vertical levels
    * `integer`: units = count
* `vertical_interface_dimension`: number of vertical interfaces
    * `integer`: units = count
* `vertical_layer_index`: index of a particular vertical level
    * `integer`: units = count
* `vertical_interface_index`: index of a particular vertical interface
    * `integer`: units = count
* `index_of_bottom_vertical_layer`: Index of bottom vertical layer
    * `integer`: units = index
* `index_of_top_vertical_layer`: Index of top vertical layer
    * `integer`: units = index
* `index_of_bottom_vertical_interface`: Index of bottom vertical interface
    * `integer`: units = index
* `index_of_top_vertical_interface`: Index of top vertical interface
    * `integer`: units = index
* `thread_block_dimension`: Total number of thread blocks which the host model may use to call CCPP physics run groups during the CCPP run phase.
    * `integer`: units = none
* `thread_block_index`: Number of current thread block. This variable may only be used during CCPP run phase
    * `integer`: units = none
## constants
* `angular_velocity_of_earth_rotation`: Angular velocity of Earth's rotation
    * `real(kind=kind_phys)`: units = rad s-1
* `avogadro_number`: Avogadro number
    * `real(kind=kind_phys)`: units = molecules mole-1
* `base_state_surface_pressure_for_hybrid_vertical_coordinate`: Base state surface pressure for hybrid vertical coordinate
    * `real(kind=kind_phys)`: units = Pa
* `boltzmann_constant`: Boltzmann constant
    * `real(kind=kind_phys)`: units = J K-1
* `composition_dependent_gas_constant_of_dry_air`: Gas Constant of dry air (composition-dependent)
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `composition_dependent_mean_molecular_dry_air_weight_at_mid_level`: Mean molecular weight of dry air at mid-level (composition-dependent)
    * `real(kind=kind_phys)`: units = g mol-1
* `composition_dependent_ratio_of_dry_air_gas_constant_to_specific_heat_at_constant_pressure`: Ratio of dry air gas constant to specific heat at constant pressure (composition-dependent)
    * `real(kind=kind_phys)`: units = 1
* `composition_dependent_ratio_of_water_vapor_to_dry_air_gas_constants_minus_one`: Ratio of water vapor gas constant to dry air gas constant minus one (composition-dependent)
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `composition_dependent_specific_heat_of_dry_air_at_constant_pressure`: Specific heat of dry air at constant pressure (composition-dependent)
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `coriolis_expansion_coefficient`: Coriolis expansion coefficient
    * `real(kind=kind_phys)`: units = 1
* `density_of_dry_air_at_stp`: density of dry air at STP
    * `real(kind=kind_phys)`: units = kg m-3
    * IC file input names: RHO, cnst_RHO
* `density_of_liquid_water_at_0c`: density of liquid water at 0C
    * `real(kind=kind_phys)`: units = kg m-3
* `freezing_point_of_water`: Freezing point of water
    * `real(kind=kind_phys)`: units = K
* `gas_constant_of_dry_air`: Gas constant of dry air
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `gas_constant_of_water_vapor`: Gas constant of water vapor
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `gravitational_acceleration`: Gravitational acceleration
    * `real(kind=kind_phys)`: units = m s-2
* `inverse_molecular_nitrogen_weight`: inverse molecular weight of N2
    * `real(kind=kind_phys)`: units = mol g-1
* `inverse_molecular_oxygen_weight`: inverse molecular weight of O2
    * `real(kind=kind_phys)`: units = mol g-1
* `latent_heat_of_fusion_of_water_at_0c`: latent heat of fusion of water at 0C
    * `real(kind=kind_phys)`: units = J kg-1
* `latent_heat_of_vaporization_of_water_at_0c`: latent heat of vaporization of water at 0C
    * `real(kind=kind_phys)`: units = J kg-1
* `mean_molecular_dry_air_weight`: Mean molecular weight of dry air
    * `real(kind=kind_phys)`: units = mol g-1
* `molecular_nitrogen_mixing_ratio_wrt_dry_air`: N2 mass mixing mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
* `molecular_oxygen_mixing_ratio_wrt_dry_air`: O2 mass mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
* `molecular_conductivity_wrt_dry_air`: Molecular conductivity with respect to dry air
    * `real(kind=kind_phys)`: units = J m-1 s-1 K-1
* `molecular_viscosity_wrt_dry_air`: Molecular viscosity with respect to dry air
    * `real(kind=kind_phys)`: units = kg m-1 s-1
* `molecular_weight_of_cfc11`: Molecular weight of CFC-11
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_cfc12`: Molecular weight of CFC-12
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_ch4`: Molecular weight of CH4
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_co2`: Molecular weight of CO2
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_dms`: Molecular weight of DMS
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_dry_air`: Molecular weight of dry_air
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_h2o`: Molecular weight of H2O
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_h2o2`: Molecular weight of H2O2
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_nh4`: Molecular weight of nh4
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_n2o`: Molecular weight of N2O
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_o3`: Molecular weight of O3
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_so2`: Molecular weight of SO2
    * `real(kind=kind_phys)`: units = g mol-1
* `molecular_weight_of_so4`: Molecular weight of SO4
    * `real(kind=kind_phys)`: units = g mol-1
* `pi_constant`: pi
    * `real(kind=kind_phys)`: units = 1
* `plancks_constant`: Planck's constant
    * `real(kind=kind_phys)`: units = J s
* `radius_of_earth`: Radius of the Earth
    * `real(kind=kind_phys)`: units = m
* `ratio_of_dry_air_to_water_vapor_gas_constants`: Ratio of dry air gas constant to water vapor gas constant
    * `real(kind=kind_phys)`: units = 1
* `ratio_of_dry_air_to_water_vapor_gas_constants_minus_one`: Ratio of dry air gas constant to water vapor gas constant minus one
    * `real(kind=kind_phys)`: units = 1
* `ratio_of_h2o_to_dry_air_molecular_weights`: Ratio of molecular weight of h2o to molecular weight of dry air
    * `real(kind=kind_phys)`: units = 1
* `ratio_of_specific_heat_of_dry_air_to_specific_heat_of_water_vapor`: Ratio of the specific heat of dry air to the specific heat of water vapor
    * `real(kind=kind_phys)`: units = 1
* `ratio_of_specific_heat_of_water_vapor_to_specific_heat_of_dry_air`: Ratio of the specific heat of water vapor to the specific heat of dry air
    * `real(kind=kind_phys)`: units = 1
* `reciprocal_of_gravitational_acceleration`: Reciprocal of gravitational acceleration
    * `real(kind=kind_phys)`: units = s2 m-1
* `reciprocal_of_radius_of_earth`: Reciprocal of the radius of the Earth
    * `real(kind=kind_phys)`: units = m-1
* `reference_pressure_at_surface0`: Reference pressure at surface
    * `real(kind=kind_phys)`: units = Pa
* `reference_temperature_at_sea_level`: Reference temperature at sea level
    * `real(kind=kind_phys)`: units = K
* `reference_temperature_lapse_rate`: Reference temperature lapse rate
    * `real(kind=kind_phys)`: units = K m-1
* `seconds_in_calendar_day`: Seconds in calendar day
    * `real(kind=kind_phys)`: units = s
* `seconds_in_sidereal_day`: Seconds in sidereal day
    * `real(kind=kind_phys)`: units = s
* `specific_heat_of_dry_air_at_constant_pressure`: Specific heat of dry air at constant pressure
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `specific_heat_of_fresh_ice`: Specific heat of fresh ice
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `specific_heat_of_liquid_water_at_20c`: specific heat of liquid water at 20C
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `specific_heat_of_water_vapor_at_constant_pressure`: Specific heat of water vapor at constant pressure
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `speed_of_light_in_vaccum`: Speed of light in a vacuum
    * `real(kind=kind_phys)`: units = m s-1
* `stefan_boltzmanns_constant`: Stefan-Boltzmann constant
    * `real(kind=kind_phys)`: units = W m-2 K-4
* `triple_point_temperature_of_water`: Triple point temperature of water
    * `real(kind=kind_phys)`: units = K
* `ratio_of_water_vapor_to_dry_air_gas_constants_minus_one`: (Rwv / Rdair) - 1.0
    * `real(kind=kind_phys)`: units = 1
* `universal_gas_constant`: Universal gas constant
    * `real(kind=kind_phys)`: units = J K-1 kmol-1
* `us_standard_atmospheric_pressure_at_sea_level`: US standard atmospheric pressure at sea level
    * `real(kind=kind_phys)`: units = Pa
* `von_karman_constant`: Von Karman constant
    * `real(kind=kind_phys)`: units = 1
## coordinates
* `latitude`: Latitude
    * `real(kind=kind_phys)`: units = radians
    * IC file input names: lat
* `longitude`: Longitude
    * `real(kind=kind_phys)`: units = radians
    * IC file input names: lon
* `gravitational_acceleration`: Gravitational acceleration
    * `real(kind=kind_phys)`: units = m s-2
* `cell_area`: Cell area
    * `real(kind=kind_phys)`: units = steradian
    * IC file input names: area
* `cell_weight`: Cell weight
    * `real(kind=kind_phys)`: units = none
## state_variables
Note that appending '_on_previous_timestep' to standard_names in this section yields another valid standard_name
* `physics_state_due_to_dynamics`: Physics state due to dynamics
    * `physics_state(kind=kind_phys)`: units = none
* `timestep_for_physics`: Timestep for physics
    * `integer(kind=kind_phys)`: units = s
    * IC file input names: mdt
* `total_tendency_of_physics`: Total tendency of physics
    * `physics_tend(kind=kind_phys)`: units = none
* `air_pressure_at_top_of_atmosphere_model`: Air pressure at top of atmosphere model
    * `real(kind=kind_phys)`: units = Pa
* `air_pressure_at_sea_level`: Air pressure at sea level
    * `real(kind=kind_phys)`: units = Pa
* `surface_air_pressure`: Surface air pressure
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: ps, state_ps
* `surface_pressure_of_dry_air`: Surface pressure of dry air
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: psdry, state_psdry
* `geopotential_at_surface`: Geopotential at surface
    * `real(kind=kind_phys)`: units = m2 s-2
    * IC file input names: phis, state_phis
* `air_temperature`: Air temperature
    * `real(kind=kind_phys)`: units = K
    * IC file input names: T, state_t
* `air_temperature_on_previous_timestep`: Air temperature on previous timestep
    * `real(kind=kind_phys)`: units = K
* `x_wind`: Horizontal wind in a direction perdendicular to y_wind
    * `real(kind=kind_phys)`: units = m s-1
    * IC file input names: u, state_u
* `y_wind`: Horizontal wind in a direction perdendicular to x_wind
    * `real(kind=kind_phys)`: units = m s-1
    * IC file input names: v, state_v
* `dry_static_energy`: Dry static energy Content of Atmosphere Layer
    * `real(kind=kind_phys)`: units = J kg-1
    * IC file input names: s, state_s
* `lagrangian_vertical_coordinate`: flag indicating if vertical coordinate is lagrangian
    * `logical(kind=)`: units = flag
* `lagrangian_tendency_of_air_pressure`: Vertical pressure velocity
    * `real(kind=kind_phys)`: units = Pa s-1
    * IC file input names: omega, state_omega
* `air_pressure`: Midpoint air pressure
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pmid, state_pmid
* `air_pressure_of_dry_air`: Dry midpoint pressure
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pmiddry, state_pmiddry
* `pressure_thickness`: Pressure thickness
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pdel, state_pdel
* `pressure_thickness_of_dry_air`: Pressure thickness of dry air
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pdeldry, state_pdeldry
* `reciprocal_of_pressure_thickness`: Reciprocal of pressure thickness
    * `real(kind=kind_phys)`: units = Pa-1
    * IC file input names: rpdel, state_rpdel
* `reciprocal_of_pressure_thickness_of_dry_air`: Reciprocal of pressure thickness of dry air
    * `real(kind=kind_phys)`: units = Pa-1
    * IC file input names: rpdeldry, state_rpdeldry
* `ln_of_air_pressure`: Ln of air pressure
    * `real(kind=kind_phys)`: units = 1
    * IC file input names: lnpmid, state_lnpmid
* `log_of_air_pressure_of_dry_air`: Log of air pressure of dry air
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: lnpmiddry, state_lnpmiddry
* `inverse_exner_function_wrt_surface_pressure`: inverse exner function w.r.t. surface pressure, (ps/p)^(R/cp)
    * `real(kind=kind_phys)`: units = 1
    * IC file input names: exner, state_exner
* `geopotential_height`: Geopotential height
    * `real(kind=kind_phys)`: units = m
    * IC file input names: zm, state_zm
* `constituent_mixing_ratio`: Constituent mixing ratio
    * `real(kind=kind_phys)`: units = kg/kg moist or dry air depending on type
* `air_pressure_at_interface`: Air pressure at interface
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pint, state_pint
* `air_pressure_of_dry_air_at_interface`: Air pressure of dry air at interface
    * `real(kind=kind_phys)`: units = Pa
    * IC file input names: pintdry, state_pintdry
* `ln_of_air_pressure_at_interface`: Ln of air pressure at interface
    * `real(kind=kind_phys)`: units = 1
    * IC file input names: lnpint, state_lnpint
* `ln_of_air_pressure_of_dry_air_at_interface`: Ln of air pressure of dry air at interface
    * `real(kind=kind_phys)`: units = 1
    * IC file input names: lnpintdry, state_lnpintdry
* `largest_model_top_pressure_that_allows_molecular_diffusion`: Largest model top pressure that allows molecular diffusion
    * `real(kind=kind_phys)`: units = Pa
* `flag_for_molecular_diffusion`: Flag for molecular diffusion
    * `logical(kind=kind_phys)`: units = flag
* `flag_for_physics_grid_initialization`: Flag to indicate if physics grid is initialized
    * `logical(kind=kind_phys)`: units = flag
* `geopotential_height_at_interface`: Geopotential height at interface
    * `real(kind=kind_phys)`: units = m
    * IC file input names: zi, state_zi
* `column_integrated_total_kinetic_and_static_energy_of_initial_state`: Column integrated total kinetic and static energy of initial state
    * `real(kind=kind_phys)`: units = J m-2
    * IC file input names: te_ini, state_te_ini
* `column_integrated_total_kinetic_and_static_energy_of_current_state`: Column integrated total kinetic and static energy of current state
    * `real(kind=kind_phys)`: units = J m-2
    * IC file input names: te_cur, state_te_cur
* `column_integrated_total_water_of_initial_state`: Column integrated total water of initial state
    * `real(kind=kind_phys)`: units = kg m-2
    * IC file input names: tw_ini, state_tw_ini
* `column_integrated_total_water_of_current_state`: Column integrated total water of current state
    * `real(kind=kind_phys)`: units = kg m-2
    * IC file input names: tw_cur, state_tw_cur
* `tendency_of_temperature`: Change in temperature from a parameterization
    * `real(kind=kind_phys)`: units = K s-1
* `tendency_of_air_temperature_due_to_model_physics`: Total change in temperature from a                               physics suite
    * `real(kind=kind_phys)`: units = K s-1
    * IC file input names: dTdt, tend_dtdt
* `tendency_of_potential_temperature`: Change in potential temperature from a parameterization
    * `real(kind=kind_phys)`: units = K s-1
* `total_tendency_of_potential_temperature`: Total tendency of potential temperature
    * `real(kind=kind_phys)`: units = K s-1
* `tendency_of_x_wind`: Change in x wind from a parameterization
    * `real(kind=kind_phys)`: units = m s-2
* `tendency_of_x_wind_due_to_model_physics`: Total tendency of x wind
    * `real(kind=kind_phys)`: units = m s-2
    * IC file input names: dudt, tend_dudt
* `tendency_of_y_wind`: Change in y wind from a parameterization
    * `real(kind=kind_phys)`: units = m s-2
* `tendency_of_y_wind_due_to_model_physics`: Total tendency of y wind
    * `real(kind=kind_phys)`: units = m s-2
    * IC file input names: dvdt, tend_dvdt
* `surface_energy_flux`: Surface energy flux
    * `real(kind=kind_phys)`: units = W m-2
* `cumulative_boundary_flux_of_total_energy`: Cumulative boundary flux of total energy
    * `real(kind=kind_phys)`: units = W m-2
* `cumulative_boundary_flux_of_total_water`: Cumulative boundary flux of total water
    * `real(kind=kind_phys)`: units = W m-2
* `reference_pressure`: reference pressure 
    * `real(kind=kind_phys)`: units = Pa
* `us_standard_atmospheric_pressure_at_sea_level`: US Standard Atmospheric pressure at sea level
    * `real(kind=kind_phys)`: units = Pa
* `reference_pressure_at_surface`: reference pressure at surface
    * `real(kind=kind_phys)`: units = Pa
* `reference_pressure_normalized_by_surface_pressure`: reference pressure normalized by surface pressure
    * `real(kind=kind_phys)`: units = 1
* `exner_function`: exner function
    * `real(kind=kind_phys)`: units = 1
* `potential_temperature`: potential temperature
    * `real(kind=kind_phys)`: units = K
* `potential_temperature_on_previous_timestep`: potential temperature on previous timestep
    * `real(kind=kind_phys)`: units = K
* `pressure_dependent_gas_constant_of_dry_air`: Pressure dependent gas constant of dry air
    * `real(kind=kind_phys)`: units = J kg-1 K-1
* `pressure_dependent_ratio_of_dry_air_to_water_vapor_gas_constants_minus_one`: (Rwv / Rdair) - 1.0
    * `real(kind=kind_phys)`: units = 1
## diagnostics
* `total_precipitation_rate_at_surface`: Total precipitation rate at surface
    * `real(kind=kind_phys)`: units = m s-1
## constituents

Please note that in the standard names below `moist_air` refers to dry air + water vapor.

* `number_of_chemical_species`: Number of chemical species
    * `integer(kind=kind_phys)`: units = count
* `number_of_tracers`: Number of tracers
    * `integer(kind=kind_phys)`: units = count
* `specific_humidity`: Water vapor specific humidity (ratio of water vapor mass to the mass of moist air)
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: Q, cnst_Q
* `water_vapor_mixing_ratio_wrt_dry_air`: Ratio of water vapor mass to the mass of dry air
    * `real(kind=kind_phys)`: unites = kg kg-1
* `mole_fraction_of_water_vapor`: Mole fraction of water vapor
    * `real(kind=kind_phys)`: units = mole mole-1
* `cloud_liquid_water_mixing_ratio_wrt_moist_air`: Ratio of cloud liquid water mass to the mass of moist air
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: CLDLIQ, cnst_CLDLIQ
* `cloud_liquid_water_mixing_ratio_wrt_dry_air`: Ratio of cloud liquid water mass to the mass of dry air
    * `real(kind=kind_phys)`: units = kg kg-1
* `cloud_ice_mixing_ratio_wrt_moist_air`: Ratio of the mass of cloud ice to the mass of moist air
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: CLDICE, cnst_CLDICE
* `cloud_ice_mixing_ratio_wrt_dry_air`: Ratio of the mass of cloud ice to the mass of dry air
    * `real(kind=kind_phys)`: units = kg kg-1
* `rain_water_mixing_ratio_wrt_moist_air`: Ratio of the mass of rain water to the mass of moist air
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: RAINQM, cnst_RAINQM
* `rain_water_mixing_ratio_wrt_dry_air`: Ratio of the mass of rain water to the mass of dry air
    * `real(kind=kind_phys)`: units = kg kg-1
* `snow_water_mixing_ratio_wrt_moist_air`: Ratio of the mass of snow water to the mass of moist air
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: SNOWQM, cnst_SNOWQM
* `snow_water_mixing_ratio_wrt_dry_air`: Ratio of the mass of snow water to the mass of dry air
    * `real(kind=kind_phys)`: units = kg kg-1
* `volume_mixing_ratio_ch4`: CH4 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: ch4vmr
* `volume_mixing_ratio_co`: CO volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: covmr
* `volume_mixing_ratio_co2`: CO2 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: co2vmr
* `volume_mixing_ratio_ccl4`: CCL4 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: ccl4vmr
* `volume_mixing_ratio_cfc11`: CFC11 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: f11vmr
* `volume_mixing_ratio_cfc12`: CFC12 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: f12vmr
* `volume_mixing_ratio_cfc113`: CFC113 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: f113vmr
* `volume_mixing_ratio_cfc22`: CFC22 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: f22vmr
* `volume_mixing_ratio_o2`: O2 volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: o2vmr
* `volume_mixing_ratio_n2o`: N2O volume mixing ratio
    * `real(kind=kind_phys)`: units = kg kg-1
    * IC file input names: n2ovmr
## standard_variables
Standard / required CCPP variables
* `ccpp_error_message`: Error message for error handling in CCPP
    * `character(kind=len=512)`: units = 1
* `ccpp_error_flag`: Error flag for error handling in CCPP
    * `integer(kind=)`: units = flag
