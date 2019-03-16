For our deep learning applications, we need to store 

* images
* meta data about the images that we can use for truth labels

## Why ROOT?
We store our data using tools from the [ROOT data analysis framework](https://root.cern.ch/).
The ROOT framework allows us to store data as C++ classes, which allows us to capture complex relationships between data. This can be contrasted to a more simple way of storing data, such as an excel spreedsheet or text file.

For example, let's say we want to store information about a particle interaction in our detector.  A table in a text file might look like:

| interaction index | number of particles | particle id num | momentum x | momentum y | momentum Z | energy |  
| :-----------------:| :------------------:|:---------------:|:----------:| :---------:|:----------:|:-------:|
| 0 | 2 | 13 | 0.65 | -0.5 | 0.4 | 0.92 |
| 0 | 2 | 11 | 0.2 | 0.1 | -0.1 | 0.245 |

This is fine, but we need to parse what can be a quite complicated list.  For example, we might have information about the trajectory of the particle, i.e. the steps it takes in the detector. We'd have to define a table format that can keep that info. And, even once we store the data in this way, we'd probably want to create data objects which capture the relationships between the numbers more naturally.

For example, we might take the above information and define the following classes (written in a kind of c++ pseudocode):

```
class Interaction {
  vector<Particle> particles;
};

class Particle {
   int particle_id;
   vector<float> fourmomentum;
   float mass;
   vector<Point> trajectory;
};

class Point {
   vector<float> xyzt;
   vector<floaT> direction;
};
```
The complicated, nested relationship between pieces of the data is captured in the structure of the classes.
With the data represented as objects, we can more easily use this information to do analyses.

In ROOT, we can create these objects and fill their values.
We can then write instances of these classes to a file. Later on, when we load the
file, we can ask for the class instances to be recreated with the values they previously had.
Under the hood, ROOT takes the data and stores it as a table of numbers in the file
(i.e. serializes it). What's convenient is that we do not have to write the code for how to move the data in and out of the file storage format.

## LArTPC images

For our purposes, the analysis of images from liquid argon time projection chambers (LArTPCs) requires us to be able to store image data.  This can be represented as a set of values in some 2D matrix.  In addition to the values themselves, one important thing we want to do is to assign a coordinate system over the image data appropriate for the detector.  Over the columns of the matrix we want to assign a wire number, while over the rows of the matrix we want to map a time. Time is measured in "ticks", which corresponds to the cycles of a clock within the electronics readout system. This clock has a frequency of 2 MHz or one cycle every 0.5 microseconds. At each clock cycle, the electronics readout system records a voltage on each wire. If we readout the voltage over the wires for some set number of ticks, we now have numbers which we can arrange into a 2D matrix, i.e. an image format.

(figure showing data for one wire)

(figure showing exampe lartpc image data in false RGB color)

We have created a library, `LArCV`, that has a way to represent, manipulate, and store our image-like data.

## `larcv::Image2D` and `larcv::ImageMeta` classes

Arguably, the two most important objects in the `LArCV` library is the `Image2D` and `ImageMeta` classes. As one might infer, the `Image2D` class is what we use to store the data.  As for the `ImageMeta` class, it is the class that stores the important correspondence between the 2D array of numbers in the `Image2D` to the (wire,tick) coordinate system.  So important is the meta object, that one needs to define a meta in order to make a `Image2D` object.

Here are the constructors of the `ImageMeta` and `Image2D` classes (as of 3/20/2019):

```
```