## Traffic Light Detection:
The camera image data is used to classify the color of the upcoming traffic light and publish the index of the waypoint for nearest upcoming red lights. 

### Traffic Light Classifier
Model files are currently stored on the Teams Drive [FusionX Google Drive](https://drive.google.com/open?id=13CqDIlbU4wImzOfS4R_3AzWTdfOKPMoD).

Need to investigate how to add to repo later.  
Git LFS will **NOT** work because it doesn't support public forked repos.

Classifier model files should be stored in:
/ros/src/tl_detector/light_classification/models/

Model versions:

* MobileNet-tl-weights-5-116-val_acc-0.94.hdf5
    - Initial MobileNet model 3/25/2018

* ResNet50-tl-weights-3-171-val_acc-1.00.hdf5
    - Initial ResNet model 3/25/2018


### Closest Waypoint
The base waypoints provides the complete list of waypoints for the course. Using the car's current location and the coordinates for the traffic lights, the nearest visible traffic light ahead of the vehicle is identified. The closest waypoint index is published to the waypoint updater node.