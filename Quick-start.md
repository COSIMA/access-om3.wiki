## Download sources and build `access-om3` executable (optional)

Follow the steps in the [README](https://github.com/COSIMA/access-om3#readme).

### Build `access-om3` executable (optional)

See https://github.com/COSIMA/access-om3/wiki/Building if you want to build access-om3 yourself.

Otherwise you can use the precompiled executable **TODO: update**
`/g/data/v45/aek156/access-om3-build/access-om3/bin/access-om3-a47478d`
which requires membership of the `v45` project - apply at https://my.nci.org.au/mancini/project/v45 if needed.

## Setting up a configuration

There's a test configuration in the `accessom3_exe` branch of the `MOM6-CICE6-WW3` repo:
https://github.com/COSIMA/MOM6-CICE6-WW3/tree/accessom3_exe

Clone and switch to the `accessom3_exe` branch:
```
git clone https://github.com/COSIMA/MOM6-CICE6-WW3.git
cd COSIMA/MOM6-CICE6-WW3
git checkout accessom3_exe
```

If you've compiled your own executable you'll need to edit `exe` in `config.yaml` to point to it.

Until [this PR is merged](https://github.com/payu-org/payu/pull/333) you need to [jump through some hoops](https://github.com/COSIMA/access-om3/issues/15#issuecomment-1463219077) to enable a customised `payu` that can run the model. Once that's been set up, you need to do 
```
conda activate my_env
```
every time you log in.

The executable requires some custom modules, so do this every time you log in (more details [here](https://github.com/payu-org/payu/issues/337)):
```
module use /g/data/ik11/spack/0.19.0/share/modules/linux-rocky8-cascadelake
```

## Running

Now you're ready to run:
```
payu run
```
