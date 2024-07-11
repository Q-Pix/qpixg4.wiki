## Macro

There are various "macros" in the `Q_PIX_GEANT4/macros/` folder which all have more or less the same structure. We will describe some of that structure here.

First the `Geant4` verbose levels are set. Then the `Geant4` messengers are declared. These messengers are the `G4GenericMessenger` defined in the code to allow for user inputs. Next, we initialize the run and set the seed. 

If you are using `Marley` or `Supernova` you will need to set up the other parameters shown here: 
```bash
/control/verbose 1
/run/verbose 1
/tracking/verbose 0

# output path
/Inputs/root_output ../output/proton.root

# initialize run
/run/initialize
/random/setSeeds 0 31
```

The `Marley` and `Supernova` examples do not have much which can be tweaked in the macro. However, if you are using the General Particle Source (GPS) then you have much more macro flexibility. 

For example you can include point, volume, and plane sources. You also have access to uniform, gaussian, and mono energetic energy sets.
The following examples show these three templates:
```bash
Template_ParticleGun_Plane.macro
Template_ParticleGun_Sphere.macro
```
for more examples look at the GPS documentation. 


The other feature is generating radioactive decays, this is done by using the GPS to make a radioactive ion, giving it a small energy, and forcing it to decay. 
For details see `Template_IonGun_Radioactive.macro`.

One note all of the template macros have the nuclear limits in them. 
```bash 
# limit radioactive decay chains
# use if needed
#/grdm/nucleusLimits 1 35 1 17  # aMin aMax zMin zMax
```
What this dose is limit the decay chains, since often some isotopes live for very long times we dont need to simulate them. 


