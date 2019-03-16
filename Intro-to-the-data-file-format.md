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

This is fine, but we need to parse what can be a quite complicated list.  For example, we might have information about the trajectory of the particle, i.e. the steps it takes in the detector. We'd have to define a table format that can keep that info. And, even once we store the data in this way, we'd probably want to fill up data objects we can use in our code.

In ROOT, this is done for us.  In the above example, we can define some classes.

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

With these, we have objects that describe the interaction.  
The complicated, nested relationship between pieces of the data is captured in the structure of the classes.
With the data represented as objects, we can more easily use this information to do analyses.

In ROOT, we can create these objects and fill their values.
We can then write instances of these classes to a file. Later on, when we load the
file, we can ask for the class instances to be recreated with the values they previously had.
Of course, under the hood, ROOT takes the data and stores it as a table of numbers in the file
(i.e. serializes it). What's convenient is that we do not have to write the code for how to move the data in and out of a file storage format.

## For LArTPC images

For our purposes, the analysis of images from liquid argon time projection chambers (LArTPCs) requires us to be able to store image data.  This can represented as a set of values in some 2D matrix.  

