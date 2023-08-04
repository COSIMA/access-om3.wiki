We have [adopted the NUOPC driver from CESM](https://github.com/COSIMA/access-om3/discussions/13). 

# Component initialisation

Model component initialisation strategy is specified through a combination of flags set in the `nuopc.runconfig` configuration file and the input parameter files for each component.

The [`start_type`](https://github.com/search?q=repo%3ACOSIMA%2FMOM6-CICE6+path%3Anuopc.runconfig+start_type&type=code) parameter in the `ALLCOMP_attributes` section of `nuopc.runconfig` can be set to one of three values (note that the `access-om3` Payu driver automatically sets this parameter depending on whether the run is an initial or restart run):

- `"startup"` specifying an initial run,
- `"continue"` specifying a run starting from restart files,
- `"branch"` specifying a run starting from restart files in which properties of the output history files may be changed - not used here.

These have the following effects on each ACCESS-OM3 component’s parameters settings:

## MOM6
See [MOM6 NUOPC cap](https://github.com/mom-ocean/MOM6/blob/b61b29ec1611ee222fcd114ee2b667bbe98ce8f4/config_src/drivers/nuopc_cap/mom_cap.F90#L545) for details.

`start_type` | Interaction with model parameters (from `input.nml`)
:-- | :--
`"startup"` | Sets parameter `restartfiles = "n"`.
`"continue"` / `"branch"` | Hardcoded to use restart file specified in a local file `rpointer.ocn`.

Note, users should let NUPOC set the `restartfiles` parameter. It should not be specified in `input.nml`.

## CICE6

See [CICE6 NUOPC cap](https://github.com/ESCOMP/CICE/blob/34dc66707f6b691b1689bf36689591af3e8df270/cicecore/drivers/nuopc/cmeps/ice_comp_nuopc.F90#L404) for details.

`start_type` | Interaction with model parameters (from `ice_in`)
:-- | :--
`"startup"` | Sets parameter `runtype = "initial"`. The type of CICE startup can be further configured using the `ice_ic` parameter in `ice_in` - see [here](https://cice-consortium-cice.readthedocs.io/en/cice6.2.0/user_guide/ug_implementation.html#initialization-and-restarts).
`"continue"` / `"branch"` | Sets parameters `restart = .true.` , `runtype = "continue"` and `use_restart_time = .true.` so uses restart specified in file specified in parameter `pointer_file`.

Note, users should let NUPOC set the `restart`, `runtype` and `use_restart_time` parameters. They should not be specified in `ice_in`.

## CDEPS components (DATM, DROF)
See e.g. the [atm NUOPC cap](https://github.com/COSIMA/access-om3/blob/master/CDEPS/extra_sources/atm_comp_nuopc.F90#L641) and [here](https://github.com/ESCOMP/CMEPS/blob/98dcf46c8886104b95cddfd5b02588b3dd9f6722/cesm/driver/ensemble_driver.F90#L213) for details.

`start_type` | Interaction with model parameters (from `d{model_name}_in`)
:-- | :--
`"startup"` | Does not attempt to read any restarts regardless of parameter values.
`"continue"` / `"branch"` | If parameter `skip_restart_read = .false.`, then reads restart specified in file `rpointer.{model_name}` or reads restart specified in parameter `restfilm` if it isn't set to `"null"` - see [here](https://github.com/ESCOMP/CDEPS/blob/f027aa64285fb9ddad9be5c5837a6e6e279e6051/dshr/dshr_mod.F90#L992).

Note, restarts are used for the CDEPS components in ACCESS-OM3 only for performance reasons. They’re not needed to restart exactly, but they reduce startup cost associated with reading the input dataset time axis information - see [here](https://escomp.github.io/CDEPS/versions/master/html/design_details.html#restart-files) for more detail.