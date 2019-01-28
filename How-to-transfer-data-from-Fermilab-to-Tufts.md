
## Summary

* create singularity container with tools for transferring on meitner
* ???
* profit


# Creating the singularity container

* Log into meitner
* copy the singularity setup script from here `/media/hdd1/nutufts/setup_files/`. You need version 2 (which is the version run on the Tufts grid). A good place for it is in your home directory: `~/` or `$HOME`

      cp /media/hdd1/nutufts/setup_files/setup_singularity2.sh $HOME/

* source the script to setup singularity (i.e. be able to run it).  You need to do this everytime you start a new shell.

      source ~/setup_singularity2.sh


* make a working directory to build a new container. We provide an example below, but you make whatever directory you want. (doesn't have to be in the same directory as the setup script for example.)

       mkdir containers

* go into the directory and clone the github repository that contains the build instructions for the container.

      cd containers
      git clone https://github.com/larbys/singularity-xrootd

*  

      
