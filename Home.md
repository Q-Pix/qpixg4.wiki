## Welcome to the Q_PIX_GEANT4 wiki!

### An introduction 
This is a Geant4 based code which has been tailored to simulate particle interaction in a Liquid Argon (LAr) box that resembles and DUNE APA. The current framework allows for simulating general particle interactions via Geant4's builtin `ParticleGun`. It also interfaces with [Marley](https://github.com/MARLEY-MC/marley/tree/develop) which simulates neutrino interactions on Argon. The code base also allow for various radiogenic backgrounds to be simulated from their appropriate geometry. 


### WIKI Guide
Here in the main page of the wiki. We will go through grabbing the project, building, and running the example. For details about the classes/CPP files we refer you to the source code, the Geant4 guide, or talking to Austin or Johnny. Some miscellaneous items will be covered in the pages on the right.

### Building
Before building you will need `Geant4`, `ROOT`, and `Marley` installed and setup. See the page on the right for the `Marley` setup. For an example these need to run in order to setup the environment.
```bash
source ~/software/GEANT4/geant4.10.06/bin/geant4.sh
source ~/software/ROOT/build/bin/thisroot.sh
source ~/software/MARLEY/marley/setup_marley.sh
```

Firstly we need to clone the directory, so you should open a terminal and go to a directory you want the project to be in
```
git clone https://github.com/Q-Pix/Q_PIX_GEANT4.git
```

Once cloned you should go into the directory (e.g. `cd Q_PIX_GEANT4`), and now we will build the project.
```bash
cd Build
cmake ../
make
```
If everything is setup this should not have any issue and only take a few seconds. 

### getting the supernova file
In order to run the `Marley` supernova time profile you will need an external file which is in the drive [HERE](https://drive.google.com/file/d/1k8-sXe2bqhms2t3URkfTN6dpgVv_tgdL/view?usp=sharing).
You can either download it directly and place it in the `cfg` folder or you can grab it with `wget` (`brew install wget` if you dont have it).
Then form the `Q_PIX_GEANT4` directory 
```bash
cd cfg/
wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1k8-sXe2bqhms2t3URkfTN6dpgVv_tgdL' -O nusperbin2d.root
``` 

### Usage

This can be ran in a batch mode with a macro file such as the ones in the `macros` folder. For details on the macros see the macros page on the right. 

The preferred way to run the code is to pass a macro file, this can be done from the `Q_PIX_GEANT4` directory as  

```bash
./Build/app/G4_QPIX macros/Template_Supernova_Neutrino.mac
```



# Current version of qpixg4: v2.0.0

Dependencies:
* Geant4 10.7+ (Geant4.11 introduces many breaking changes)
* ROOT 6.18/06+
* marley v1.2.0+

# Old version of qpixg4: v1.2.0

Dependencies:
* Geant4 10.6+
* ROOT 6.18/06+
* marley v1.2.0+