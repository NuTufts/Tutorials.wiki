While you can get a decent amount of work done on your laptops, eventually you'll find you'll need to work on one of the machines our group has access to. This is because these machines have access to the large datasets and compute resources you will need.

In fact, as the post-docs, grad. students, and myself have found, you will probably do most of your work on the remote machines.

Here is a list of the machines and what they provide. Below we provide instructions to access them. Note that I do not list the IP addresses of most machines here as a minor barrier to hackers. You will have to access a password-protected page to see them (or ask one of the students on our group's slack).

* [Tufts](#At-Tufts)
* [Fermilab](#Fermilab)
* [Other Universities](#Other-universities)


# At Tufts

## Lab machines

We have the following machines in the lab.

* Meitner: 3 GPUs (2x1080Ti, RTX 2080Ti)
* Rubin: 1 GPU (1070)

## The Tufts cluster

On the cluster, you have access to hundreds of CPU workers along with 18 GPUs. Six of those GPUs (P100s) are in a machine that belongs to a group, and our jobs (should) have priority it.  

To access the cluster, you need to request an account. Go [here](https://research.uit.tufts.edu/) and follow the link to request an account. Mentioned that you are working with our group in order to get approved.

Our group also has a large data store on the cluster (/cluster/tufts/wongjiradlab). Here we keep analysis data for the experiments we work on.

Machines:

* login node: login in here to launch jobs. Note that you should not run a process here that takes logger than 10 minutes. It will get killed. You might even get a warning email from the cluster manager. See the wiki pages on the cluster to find out how to run a longer process along with other things you can do.
* transfer node: use this node when transferring large data files to and from the cluster

# Fermilab

The MicroBooNE machines (uboonegpvm0X.fnal.gov) provides a place to develop MicroBooNE code for LArSoft and to run short test jobs interactively. It is also the nodes you use to launch grid jobs onto FermiGrid and the OpenScienceGrid (OSG). Of course, all the original MicroBooNE data can be accessed here.

We typically work on these nodes to
* develop larsoft code
* run larsoft code to make our analysis files (larcv and larlite files) from the original microboone data format (art files)
* prep analysis files for transfer to the Tufts cluster

You need a Fermilab user and computing account along with a MicroBooNE computing account to access these machines.

machines:

* the "GPVMs": uboonegpvm0X.fnal.gov where X is between 2-6
* the build machine: uboonebuild01.fnal.gov. reserved for building larsoft code you developed.

# Other universities

We have access to machines at other universities. These typically have GPUs we can use. We also usually have our analysis software installed at these places

## MIT

* nudot: analysis software, 2xTitanXt

## Michigan

* davis: analysis software, 2xTitanXt
* mccaffrey: analysis software, 78-core CPU machine

## Columbia

* wu: analysis software, 4xTitanXt
* riverside: access to the Nevis compute cluster

## SLAC

In principle, we can get access to this cluster which has a few machines with GPUs



