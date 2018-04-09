The camera image data is used to classify the color of the upcoming traffic light and publish the index of the waypoint for nearest upcoming red lights. 

###Traffic Light Detector

The traffic light detection node takes in data from the following topics:
* **image_color**
* **current_pose** provides the vehicle's current position
* **base_waypoints** provides a complete list of waypoints of the car's course

It publishes the locations to stop for red traffic lights to the **traffic_waypoint** topic.

### Traffic Light Classifier

#### Architechture
* We  took the approach of classifying the entire image. 
* We used the transfer learning technique on the ResNet50 architecture
* We used Keras pretrained model trained on Imagenet dataset
* We freezed the first 150 layers and removed the top layers
* We added one GlobalAveragePooling2D() and one Dense layer with relu activation (size = 1024) and the final softmax layer with 4 classes (Green, None, Red, Yellow). We used two dropout layers.

|Layer (type)                 |Output Shape              |Param #   
| ------------- |:-------------:| -----:|
|image_input (InputLayer)     |(None, 224, 224, 3)       |0         
|resnet50 (Model)             |multiple                  |23587712  
|global_average_pooling2d_1  |(None, 2048)              |0         
|dropout_1 (Dropout)          |(None, 2048)              |0         
|fc1 (Dense)                  |(None, 1024)              |2098176   
|dropout_2 (Dropout)         |(None, 1024)     |0      
|predictions (Dense)          |(None, 4)                 |4100      

* Total params: 25,689,988, Trainable params: 11,037,700, Non-trainable params: 14,652,288
* We used Adam optimizer with a low learning rate (0.00001)

#### Dataset
* We prepared dataset by combining Simulator data provided by Udacity and real world samples of Rosbag data from test site. It is saved [[here]](https://www.floydhub.com/shrikondra/datasets/udacity-tl-mix)

#### Preprocessing
* Training Images were resized to (224,224) which is the input to ResNet50 architechture
* We used the preprocessing function used for training the original ResNet50 provided in the keras
* In training we used random cropping of the image;
    - rotation on the random angle (+/- 5 degrees)
    - random horizontal flipping and
    - random zooming (+/- 0.3)

#### Training
Training was done on Flyodhub.com
The code, graphs and results for the final model are available [[here]](https://www.floydhub.com/shrikondra/projects/traffic-light-classification/14)

#### Trained Models

Model files are currently stored on the Teams Drive [FusionX Google Drive](https://drive.google.com/open?id=13CqDIlbU4wImzOfS4R_3AzWTdfOKPMoD).

##### Classifier model files should be stored in : /ros/src/tl_detector/light_classification/models/

Need to investigate how to add to repo later.  
Git LFS will **NOT** work because it doesn't support public forked repos.

##### Model versions:

1) **ResNet50-UdacityRealandSimMix-Best-val_acc-1.0.hdf5** 
	- Trained on simulator data + Udacity data together.
	- Works best on rosbag file as well as on highway track

2) ResNet50-SimData-tl-weights-Best-val_acc-1.0.hdf5
	- Trained on simulator data from highway track
	- Works best only on highway track

2) ResNet50-UdacityMix-tl-weights-Best-val_acc-1.0.hdf5
	- Trained on traffic_light_bag_file.zip (Trained with Images of both glare and non-glare rosbag data)
	- Works best only on rosbag file


### Closest Waypoint
The base waypoints provides the complete list of waypoints for the course. Using the car's current location and the coordinates for the traffic lights, the nearest visible traffic light ahead of the vehicle is identified. The closest waypoint index is published to the waypoint updater node.