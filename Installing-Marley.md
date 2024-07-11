## MARLEY
The Geant4 code is directly interfaced with `Marley`, which means it needs to know where and what `Marley` is in order to be built.

You can to clone `Marley` from the develop branch. After making a directory to store 'Marley, you can enter said directory and clone 'Marley' using:
```bash
git clone -b develop https://github.com/MARLEY-MC/marley.git
```

We need to make a slight tweak to the setup_marley.sh file by adding the flowing to the end of the file:
```bash
# For building against MARLEY
export CPLUS_INCLUDE_PATH=${CPLUS_INCLUDE_PATH}:${THIS_DIRECTORY}/include
export LIBRARY_PATH=${LIBRARY_PATH}:${THIS_DIRECTORY}/build
```
Once this is comeplete you can make `Marley' by entering into the build directory and running:
```bash
cd build/
make all
```
Finally, source the `Marley` environment before building `Q_PIX_GEANT4`.
