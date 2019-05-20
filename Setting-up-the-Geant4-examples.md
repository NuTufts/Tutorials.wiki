Here we walk you through building the example programs which come with Geant4.

These are simple examples that you can play with.

This is for working on meitner.

## Summary of Steps

1. make a working directory in your userspace for the examples
2. copy the source code for the examples to your working directory
3. make a build folder in your working directory (not inside the example source code directory)
4. run cmake to create the build files
5. start the build

## Step by Step

make a working directory in your home directory, then go into it

    cd ~/
    mkdir geant4examples
    cd geant4examples

copy the source code

    cp -r /usr/local/geant4.10.4.1/examples .

make a build folder, and then go into it

    mkdir build
    cd build
    
setup the geant4 environment

    source /usr/local/geant4.10.4.1/bin/geant4.sh

use `cmake` to create the build files

    cmake ../examples/

you should see something like:

```
twongj01@meitner:~/geant4examples/build$ cmake ../examples/
-- The C compiler identification is GNU 5.4.0
-- The CXX compiler identification is GNU 5.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- G4 Examples: GDML not installed --> ChargeExchangeMC example disabled
-- G4 Examples: CLHEP external package not found  --> nanobeam disabled
-- G4PIIDATA environment variable defined
-- G4 Examples: ROOT found. --> iort_therapy example with ROOT plotter enabled.
-- G4 Examples: AIDA package not found. AnaEx03 disabled.
-- G4 Examples: HepMC package not found. --> HepMC examples disabled.
-- G4 Examples: Pythia6 package not found. --> decayer6 example disabled.
-- G4 Examples: G3TOG4 not installed --> g3tog4 examples disabled
-- Found MPI_C: /usr/lib/openmpi/lib/libmpi.so (found version "3.0") 
-- Found MPI_CXX: /usr/lib/openmpi/lib/libmpi_cxx.so (found version "3.0") 
-- Found MPI: TRUE (found version "3.0")  
-- G4 Examples: libG4mpi uses includes from: /usr/lib/openmpi/include/openmpi/opal/mca/event/libevent2021/libevent;/usr/lib/openmpi/include/openmpi/opal/mca/event/libevent2021/libevent/include;/usr/lib/openmpi/include/openmpi;/usr/lib/openmpi/include
-- G4 Examples: libG4mpi uses libraries: /usr/lib/openmpi/lib/libmpi_cxx.so;/usr/lib/openmpi/lib/libmpi.so
-- G4 Examples: TBB not installed --> TBB example disabled
-- G4 Examples: GDML not installed --> Par02 example disabled
-- G4 Examples: GDML not installed --> gdml examples disabled
-- Configuring done
-- Generating done
-- Build files have been written to: /home/twongj01/geant4examples/build
```

Now start building the source code

    make -j4


This will take awhile. Start reading some tutorials on the examples.


