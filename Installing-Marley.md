## MARLEY
The code can now be ran with marley interfaced 
https://github.com/MARLEY-MC/marley/tree/develop

you will need to clone marley from the develop branch at the moment e.g.
```bash
git clone -b develop https://github.com/MARLEY-MC/marley.git
```
and make a slight tweak to the setup_marley.sh file by adding the flowing to the enf of the file 
```bash
# For building against MARLEY
export CPLUS_INCLUDE_PATH=${CPLUS_INCLUDE_PATH}:${THIS_DIRECTORY}/include
export LIBRARY_PATH=${LIBRARY_PATH}:${THIS_DIRECTORY}/build
```
once that is done you will need to source the marley enviroment before building Q_PIX_GEANT4.
