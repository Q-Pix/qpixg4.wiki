## Geant4 Installation (if needed)

In order to install Geant4, we will need a package management software such as HomeBrew, EasyBuild, or similar. HomeBrew is commonly used on personal devices and can be found at (https://brew.sh/).
Geant4 will also need xerces-c which can be easily installed using HomeBrew (Note: If using a mac, xerces-c could already be installed. You can check by looking in /usr/local/Cellar where it is commonly located.) You can install xerces-c using the following:
```bash
brew install xerces-c
```
You will also need cmake installed. This can be done similarly: 
```bash
brew install cmake
```
In addition, you will need xQuartz which can be installed/found at (https://www.xquartz.org/).

After making a directory to include Geant (e.g. /Users/JohnDoe/Documents/software/GEANT4), you can install the latest source from (https://geant4.web.cern.ch/support/download).

Move the geant4.tar.gz (or similarly named file) to your Geant directory and unpack it . This directory should only contain the geant4.tar.gz in it. You can then unpack the file using:
```bash
tar -xzvf geant4.10.06.tar.gz
```
You will then need to make a build directory. For example, you can run:
```bash
mkdir geant4.10.06-build
```
Before building, you will need to define the following paths:
```bash
export XERCESC_DIR=/usr/local/Cellar/xerces-c/3.2.2/
export GEANT4_DIR=/Users/JohnDoe/software/GEANT4/geant4.10.06
```
Navigate to your build directory and run the following:
```
cmake -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_GDML=ON -DXERCESC_ROOT_DIR=$XERCESC_DIR -DCMAKE_INSTALL_PREFIX=$GEANT4_DIR $GEANT4_DIR
```

You can then execute the building process using the commands here: (Note: The "6" lets it compile on all 6 cores. You can change this number to be however many cores your prefer. This command may take a while.)
```bash
cmake --build . -j 6
```
Finally, you can install using:
```bash
cmake --build . --target install
```
Once this is completed, Geant4 will be installed! 

Optional: For later use, you can define a path to your Geant library. For Example:
```bash
export DYLD_LIBRARY_PATH=/Users/austinmcdonald/software/GEANT4/geant4.10.06/lib
```
