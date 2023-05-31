## Download sources and build `access-om3` executable (optional)

Follow the steps in the [README](https://github.com/COSIMA/access-om3#readme).

### Build `access-om3` executable (optional)

See https://github.com/COSIMA/access-om3/wiki/Building if you want to build access-om3 yourself.

Otherwise you can use a precompiled executable from
`/g/data/ik11/inputs/access-om3/bin/`
which requires membership of the `ik11` project - apply at https://my.nci.org.au/mancini/project/ik11 if needed.

## Setting up a configuration

There's a test configuration in the `accessom3_exe` branch of the `MOM6-CICE6` repo:
https://github.com/COSIMA/MOM6-CICE6/tree/accessom3_exe

Clone and switch to the `accessom3_exe` branch:
```
git clone https://github.com/COSIMA/MOM6-CICE6.git
cd COSIMA/MOM6-CICE6
git checkout accessom3_exe
```

If you've compiled your own executable you'll need to edit `exe` in `config.yaml` to point to it.

Running ACCESS-OM3 requires the latest `payu`. Until this is [put into the standard conda environment](https://github.com/payu-org/payu/issues/331#issuecomment-1567833177) you'll need to create a custom conda environment with the latest `payu`:
create a `~/.condarc` file as described [here](http://climate-cms.wikis.unsw.edu.au/Conda#Creating_personal_environments), then do this:
```
conda create -n my_payu python
conda activate my_payu
pip install git+https://github.com/payu-org/payu.git
```
This only needs to be done once.

The executable requires some custom modules, so you need to do this before you can run (only needs to be done once per log in):
```
conda activate my_payu
module use /g/data/ik11/spack/modules
```

## Running

Now you're ready to run:
```
payu run
```

## Where to set parameters

- run length: `restart_n`, `restart_option`, `stop_n` and `stop_option` in the `CLOCK_attributes` section of `nuopc.runconfig`
- coupling timesteps: set in `nuopc.runseq` and also in the `CLOCK_attributes` section of `nuopc.runconfig` **TODO: check!**
- component timesteps: **TODO**
- walltime limit: `walltime` in `config.yaml`