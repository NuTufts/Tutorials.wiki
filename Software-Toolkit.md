Here we have a brief introduction to our software toolkit along with links to more indepth tutorials.

The tools we most often use. Don't worry, you'll learn how to use these tools as we go along.

* ROOT: a library that does file IO, plotting, and statistical analysis. In C++ with fairly good bindings in python
* OpenCV: a library with many computer vision tools
* numpy: ubiquitous numerical library for python. Excess as handling data stored in arrays (which is just about anything)
* jupyter notebooks: an interface where you can run python commands and get interactive (and visual) feedback
* LArCV: a library our group help wrote that stores LArTPC images and metadata in the ROOT file format. Provides interfaces to deep learning frameworks
* PyTorch: the primary deep learning framework used by our group
* TensorFlow: deep learning framework sometimes used by our group and groups we collaborate with
* LArSoft: library used by the US Liquid Argon TPC program. MicroBooNE and other experiments use this library to define its file format, run simulations, perform reconstruction, and make analysis variables.
* docker, singularity: container frameworks. allows us to ship a stack of code and run it on another machine with ease. We will put our code into these containers in order to run on the Tufts grid (and hopefully the FNAL grid in the near future.)
* git: version control library. Often use github to save and share our code