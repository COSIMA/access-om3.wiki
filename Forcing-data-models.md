# Forcing

Forcing is provided via [CDEPS](https://github.com/ESCOMP/CDEPS) data models [documented here](https://escomp.github.io/CDEPS/versions/master/html/index.html), in particular

- [DATM](https://escomp.github.io/CDEPS/versions/master/html/datm.html) for the atmosphere
- [DROF](https://escomp.github.io/CDEPS/versions/master/html/drof.html) for runoff

## Coupling
- DATM and DROF are coupled to the other components via the mediator - see the [coupling architecture here](https://github.com/COSIMA/access-om3/wiki/Architecture).
- The coupled fields and remapping methods used are recorded in the mediator log output file and can be found with `grep '^ mapping' archive/output000/log/med.log`; see [here](https://escomp.github.io/CMEPS/versions/master/html/esmflds.html) for how to decode this.
- See [the Configurations page](https://github.com/COSIMA/access-om3/wiki/Configurations#coupling) for details on how the coupling is determined.

## Input data
[`datm.streams.xml`](https://github.com/ACCESS-NRI/access-om3-configs/blob/1deg_jra55do_ryf/datm.streams.xml) and [`drof.streams.xml`](https://github.com/ACCESS-NRI/access-om3-configs/blob/1deg_jra55do_ryf/drof.streams.xml) set individual input file paths for DATM and DROF respectively, relative to [this entry](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fconfig.yaml+"datm+and+drof"&type=code) in the `input` section of [`config.yaml`](https://github.com/ACCESS-NRI/access-om3-configs/blob/1deg_jra55do_ryf/config.yaml) (see [the Configurations page](https://github.com/COSIMA/access-om3/wiki/Configurations#forcing-data)).

## Ice surface wind stress

This is calculated in CICE6 (IcePack). The wind velocity, specific humidity, air density and potential temperature at the level height `zlvl` (with optionally a different height `zlvs` for scalars) are used to compute transfer coefficients used in formulas for the surface wind stress and turbulent heat fluxes.
The CICE6 forcing settings are in [namelist group `forcing_nml` in `cice_in`](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fice_in+forcing_nml&type=code). Many are unspecified and therefore take the [default values](https://cice-consortium-cice.readthedocs.io/en/cice6.4.0/user_guide/ug_case_settings.html#forcing-nml).
We use the default [`atmbndy = 'similarity'`](https://cice-consortium-cice.readthedocs.io/en/cice6.4.0/user_guide/ug_case_settings.html?highlight=atmbndy#forcing-nml), which uses a [stability-based boundary layer parameterisation based on Monin-Obukhov theory](https://cice-consortium-icepack.readthedocs.io/en/main/science_guide/sg_boundary_forcing.html#atmosphere) following [Kauffman and Large (2002)](https://github.com/CICE-Consortium/CICE/blob/main/doc/PDF/KL_NCAR2002.pdf).
We use the non-default [`highfreq = .true.`](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fice_in+highfreq&type=code) ([Roberts et al., 2015](http://dx.doi.org/10.3189/2015AoG69A760)), which uses the relative ice-atmosphere velocity to calculate the wind stress on the ice. 

## Ocean surface stress

Ocean surface stress is a combination of wind stress and ice-ocean stress.
`Foxx_taux` and `Foxx_tauy` are the components of this combined surface stress [received by the MOM6 cap](https://github.com/ACCESS-NRI/MOM6/blob/776be843e904d85c7035ffa00233b962a03bfbb4/config_src/drivers/nuopc_cap/mom_cap_methods.F90#L149-L154), and are [calculated in the mediator](https://github.com/ESCOMP/CMEPS/blob/4b636c6f794ca02d854d15c620e26644751b449b/mediator/esmFldsExchange_cesm_mod.F90#L2242-L2274).
`Foxx_taux` is a weighted sum of `Fioi_taux` (the ice-ocean stress) and `Faox_taux` (the atmosphere-ocean stress), weighted by the fraction of ice and open ocean in each cell. Similarly, `Foxx_tauy` is a weighted sum of `Fioi_tauy` and `Faox_tauy`. (The prefix `Foxx` denotes an ocean (`o`) - mediator (`x`) flux calculated by the mediator (`x`). Similarly `Fioi` denotes an ice (`i`) - ocean flux calculated by the ice component, and `Faox` indicates an atmosphere (`a`) - ocean flux calculated by the mediator. See [here](https://escomp.github.io/CMEPS/versions/master/html/esmflds.html) for details on this notation).

Thus `Fioi_taux` comes from CICE6, whereas `Faox_taux` is [calculated in the mediator](https://github.com/ESCOMP/CMEPS/blob/bc29792d76c16911046dbbfcfc7f4c3ae89a6f00/cesm/flux_atmocn/shr_flux_mod.F90#L434-L438) (similarly for the y components).

We calculate the atmosphere-ocean stresses `Faox_taux` and `Faox_tauy` using [`ocn_surface_flux_scheme = 0`](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fnuopc.runconfig+ocn_surface_flux_scheme&type=code) in `nuopc.runconfig`, which is the [default CESM1.2 scheme](https://github.com/ESCOMP/CMEPS/blob/bc29792d76c16911046dbbfcfc7f4c3ae89a6f00/cesm/flux_atmocn/shr_flux_mod.F90#L335-L506).
This [iterates towards convergence of `ustar`](https://github.com/ESCOMP/CMEPS/blob/bc29792d76c16911046dbbfcfc7f4c3ae89a6f00/cesm/flux_atmocn/shr_flux_mod.F90#L393) to a relative error of less than [`flux_convergence = 0.01`](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fnuopc.runconfig+flux_convergence&type=code), if this can be achieved in [`flux_max_iteration = 5`](https://github.com/search?q=repo%3AACCESS-NRI%2Faccess-om3-configs+path%3Adoc%2Fnuopc.runconfig+flux_max_iteration&type=code) iterations or fewer.

### TODO: describe how CICE calculates `Fioi_taux`.
- Presumably this comes from `strocnx`?
- see https://cice-consortium-cice.readthedocs.io/en/main/science_guide/sg_coupling.html#equation-tauw
