# Developing UBooNE code inside a singularity container

Instead of using the Fermilab virtual machines, it might be useful to run our code inside a singularity container and/or to develop on machine outside the lab.

## Quick Instructions: New Development Environment

ON MEITNER

Container located at `~/working/containers/singularity-sl6-cvmfs`

* start singularity container with sl6 dependencies installed 

    ```
    cvmfs_config probe
    singularity shell -B /cvmfs:/cvmfs,/media/hdd1:/media/hdd1 ~/working/containers/singularity-sl6-cvmfs/uboonecode-deps-sl6-wzmq-v2-wgdb.img
    ```
* setup ubooncode located on CVMFS
    ```
    source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
    ```
* list uboonecode versions available
    ```
    ups list -aK+ uboonecode
    ```
* setup ubooncode version (change desired version accordingly)
    ```
    setup uboonecode v08_03_00 -q e17:prof
    ```
* setup mrb
    ```
    setup mrb
    ```
* make new development environment
    ```
    mkdir dev
    cd dev
    mrb newDev
    ```
* setup shell to use local development environment (change version accordingly)
    ```
    source localProducts_larsoft_v08_03_00_e17_prof/setup
    ```
* checkout sources to work on
    ```
    cd srcs
    mrb g uboonecode
    mrb g ubcv
    ```
* setup environment for the build
    ```
    mrbsetenv
    ```
* build
    ```
    mrb i -j4
    ```

