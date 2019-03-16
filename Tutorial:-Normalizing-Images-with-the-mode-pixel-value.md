In this tutorial, our aim is to perform an analysis where we measure the mode pixel value produced by muon tracks in the detector. We also want the width of the pixel value distribution.  We will use this value to normalize the pixel values of the images we pass into the detector. 

Renormalizing the values is considered standard practice.  We do this in order to help train a network that is more easily applicable across different MC and data samples. If we know the mode and width of the pixel distribution we can try and renormalize all samples to be of a similar scale, potentially reducing systematics. (This remains to be studied, though, and would be an interesting project!)

To do this, we will use the following tools

* ROOT
* LArCV and larlite libraries
* Tufts Cluster
* Singularity Containers of our code

You can get the code we use at (add here).

## Outline of the workflow

* We get an example file to develop our code
* We make a script that makes a histogram of the pixel distributions at the peak of hits
* We make a plotting script to view the pixel distributions
* We fit a peak to the distribution
* We get a larger statistics sample by getting a list of files and then writing scripts to run each of them, using the Tufts cluster to run many files in parallel

# Setting up our software

When developing, it's easier to work on one's own laptop. However, our data requires a large list of prerequisite software.  (There will eventually by a tutorial page on instructions -- or links to instructions -- on how to build our code.)  Also, note that this software requires running in some kind of Unix environment: Linux (such as Ubuntu), OS X, or the Ubuntu Bash shell in Windows.

If you can set that up, great. But it's much easier to start by working remotely on one of the lab machines. For this tutorial, we assume you are on the `Meitner` machine in the lab.

## setting up the code using a singularity image

We will work inside a singularity container.  We'll start the container and then set up the environment variables to use the code installed inside. We do this so that (1) you do not need to build the libraries we need and (2) eventually we want to run our analysis on the Tufts cluster which requires running code inside a container.

So, first, after logging into Meitner, start the container by the following:

    $ singularity shell -B /media:/media /media/hdd1/larbys/containers/ubdl/LArbys-larbys-containers-master-ubdldev.simg
    Singularity: Invoking an interactive shell within container...
    Singularity LArbys-larbys-containers-master-ubdldev.simg:$> bash

Note that you'll get a prompt ( ..>) into which you type `bash` to get a `bash` shell.

Now, set up the `LArCV` code by typing:

    $ source /usr/local/ubdl/setenv.sh
    $ source /usr/local/ubdl/configure.sh

You can check everything is set up correctly with

    $ python -c "from larcv import larcv"
    cling::DynamicLibraryManager::loadLibrary(): libtorch.so.1: cannot open shared object file: No such file or directory

If the `libtorch.so.1` error is the only issue, then things are ok.

Note that you will need to run these steps everytime you log into the machine.

# Getting a file

After setting up the software, you'll need a test file.  Information on the data we keep at the Tufts cluster is found [here]().  However, for this tutorial, we keep a test file at

    