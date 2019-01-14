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
* setup ubooncode version
    ```
    setup uboonecode v08_03_00 -q e17:prof
    ```