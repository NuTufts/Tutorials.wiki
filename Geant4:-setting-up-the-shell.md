This is how you setup the environment variables for the Geant4

## On meitner

    source /usr/local/geant4.10.4.1/bin/geant4.sh

That's it. You can see the variables that were changed:

```
declare -x G4ABLADATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4ABLA3.1"
declare -x G4ENSDFSTATEDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4ENSDFSTATE2.2"
declare -x G4LEDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4EMLOW7.3"
declare -x G4LEVELGAMMADATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/PhotonEvaporation5.2"
declare -x G4NEUTRONHPDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4NDL4.5"
declare -x G4NEUTRONXSDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4NEUTRONXS1.4"
declare -x G4PIIDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4PII1.3"
declare -x G4RADIOACTIVEDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/RadioactiveDecay5.2"
declare -x G4REALSURFACEDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/RealSurface2.1"
declare -x G4SAIDXSDATA="/usr/local/geant4.10.4.1/share/Geant4-10.4.1/data/G4SAIDDATA1.1"
declare -x LD_LIBRARY_PATH="/usr/local/geant4.10.4.1/lib"
declare -x PATH="/usr/local/geant4.10.4.1/bin:/home/twongj01/bin:/home/twongj01/.local/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/twongj01/go/bin"
```

