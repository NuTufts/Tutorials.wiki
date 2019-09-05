
# Summary

These instructions have the specific case of members of the Tufts group in mind when providing example instructions

## pre-reqs

* account on the meitner machine
* account on the Tufts-grid
* a FNAL account
* sudo access to the meither machine

## instructions

* Make the .pkl file
* Setup certificates 
* [create singularity container with tools for transferring on meitner](https://github.com/NuTufts/Tutorials/wiki/How-to-transfer-data-from-Fermilab-to-Tufts#creating-the-singularity-container)
* Define the setup of files to transfer and transfer them
* check the transfer
* (optional) register the files into the Tufts-PUBS database in order to process the files through the DL-LEE reconstruction chain

## description of files one might want to transfer

# Make the .pkl file

* NOTE: Throughout this process, use the same fermi gpvm! 
* Log into the fermi gpvm 
* Create a work directory
      
      cd /uboone/app/users/your-username
      mkdir xferfiles
      cd xferfiles

* Setup uboone code (replace the second line with the newest version of uboonecode)
       
      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_03 -q e17:prof

* Copy the example python script to your work directory

      cp /uboone/app/users/tmw/projects/mcc9processing/make_path_list.py .

* Edit the dataset_lists variable in the python script to the files you wish to copy. File definitions can be found here: 
 https://microboone-exp.fnal.gov/at_work/AnalysisTools/    Ask someone in the dl group if you need the username and password.

* Run the script

      python make_path_list.py

* The output should be a pkl file for each entry you put in dataset_lists.py

## Copy the pkl files to the tufts cluster 

* In a separate window, log into the tufts cluster. 
* Go to the data directory (assuming mcc9 in this example)

       cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* ls to look at the contents. If a folder already exists that matches the files you want to copy, go into that folder. Otherwise, make a new folder and go into it. (i.e. mcc9_v13_bnbnue_corsika)
* copy your pkl files from fermilab to this location.

## Merge the pkl files
Do this step if you have more than one pkl file.
* In the directory from the previous step, copy the mergeing script
   
       cp /cluster/tufts/wongjiradlab/larbys/data/mcc9/sort_filelists.py .

* Edit the main function of this script to fit the files you want to copy (see the other examples in the script for guidance)

* Run the script. The output should be one pkl file.

       python sort_filelists.py

# Get certificates

* Log back into Fermilab
* Setup uboone code again

      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_03 -q e17:prof

* Run the following commands to generate certificates:
    
      setup jobsub_client
      kinit you-username
      kx509
      voms-proxy-init -noregen -rfc -voms fermilab:/fermilab/uboone/Role=Analysis
      setup jobsub_client

# Creating the singularity container

## Setup singularity on meitner and get the build instructions for the container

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

## building the container

The [readme](https://github.com/larbys/singularity-xrootd) for the repo has the general instructions. We provide instructions here as well specific to the meitner machine and for the Tufts group. 

Note, before actually building the container, we have to download some security files from Fermilab and put them in a folder in the `/tmp` directory. (We have to put the files on `/tmp` in order for the singularity build instructions to be able to find them. 

* make a personal folder on `/tmp`. (We use the value of the `USER` environment variable in the example command below.)

      mkdir /tmp/$USER

* get your login credentials from fermilab. Use your Fermilab account name, marked here as fnal-name.

      kinit fnal-name@FNAL.GOV

* we need the login credentials, because we need to transfer certificates from fermilab. We do that by 

      scp -r fnal-name@uboonegpvm04.fnal.gov:/etc/grid-security /tmp/$USER
      scp fnal-name@uboonegpvm04.fnal.gov:/etc/vomses /tmp/$USER
      scp fnal-name@uboonegpvm04.fnal.gov:/etc/krb5.conf /tmp/$USER/.

* Edit the container build file, `Singularity`, to copy the certificates from your `tmp` directory. Set the `USER` to your username (on meitner). The following line needs to be changed

      export USER=your-username

* finally, build the container. In the example below, `xfer_xrootd.img`, is used as an example, you can use whatever you like. Note that the environment variable, `SINGULARITY_BIN`, was defined by the `setup_singularity2.sh` script.

      sudo -E $SINGULARITY_BIN build xfer_xrootd.img Singularity

* copy xfer_xrootd.img to your directory on the tufts cluster once it finishes. This may take a while.

# Define the setup of files and transfer them

*log into tufts fastx - this allows you to run in a screen for long jobs 
    
      ssh your-username@fastx-dev.cluster.tufts.edu

* create a screen so that you can close your terminal without killing the transfer
    
      screen

* go to the directory you copied the container to.  In that directory run this to start the container:
 
      module load singularity
      singularity shell xfer_xrootd.img
      bash

* go to the data folder

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* edit the setup script (example_setup_container_taritree.sh) to use your username and point to your certificates.

* source the setup script
   
      source example_setup_container_taritree.sh

* Edit the file merged_xfer.py (or make a new version). In the main function, edit the mergedlist variable to point to the pkl file you made.

* Run the python script to transfer files.

      python merged_xfer.py


       



      
