## Download and build (optional)

Follow the steps in the [README](https://github.com/COSIMA/access-om3#readme) if you want to build access-om3 yourself.

Otherwise you can use the precompiled executable
`/g/data/v45/aek156/access-om3-build/access-om3/bin/access-om3-a47478d`
which requires membership of the `v45` project.

## Running a configuration

There's a test configuration in the `accessom3_exe` branch of the `MOM6-CICE6-WW3` repo:
https://github.com/COSIMA/MOM6-CICE6-WW3/tree/accessom3_exe

Clone and switch to the `accessom3_exe` branch:
```
git clone https://github.com/COSIMA/MOM6-CICE6-WW3.git
cd COSIMA/MOM6-CICE6-WW3
git checkout accessom3_exe
```

The executable requires some custom modules, so do this (or the equivalent if you built your own executable) - more details [here](https://github.com/payu-org/payu/issues/337):
```
module use /g/data/v45/aek156/spack/share/spack/modules/linux-rocky8-cascadelake
```

