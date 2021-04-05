## MARLEY
The Geant4 code is directly interfaced with `Marley`, which means it needs to know where and what `Marley` is in order to be built.

you will need to clone `Marley` from the develop branch at the moment, so go to a directory you want `Marley` to live and clone
```bash
git clone -b develop https://github.com/MARLEY-MC/marley.git
```

We need make a slight tweak to the setup_marley.sh file by adding the flowing to the end of the file 
```bash
# For building against MARLEY
export CPLUS_INCLUDE_PATH=${CPLUS_INCLUDE_PATH}:${THIS_DIRECTORY}/include
export LIBRARY_PATH=${LIBRARY_PATH}:${THIS_DIRECTORY}/build
```
once that is done you will need to make `Marley' by going into the build directory
```bash
cd build/
make all
```
Finally, source the `Marley` environment before building `Q_PIX_GEANT4`.
