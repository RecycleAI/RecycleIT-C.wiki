YOLO (You Only Look Once) is an extremely fast and accurate object detection algorithm which can be run also in real time on a video.
In the architecture, YOLOv5 consists of four main parts: input, backbone, neck, and output. The input terminal mainly contains the preprocessing of the data, including data augmentation. The backbone network extracts feature maps of different sizes from the input image by multiple convolution and pooling.
 Bottleneck in one side is used to reduce the amount of calculation and increase the speed of inference, and on the other side helps to improve the detection accuracy. As a final detection step, the head output is mainly used to predict targets of different sizes on feature maps.
 The YOLOv5 consists of four architectures, named YOLOv5s, YOLOv5m, YOLOv5l, and YOLOv5x. The main difference between them lies in the number of feature extraction modules and convolution kernels at specific locations on the network. The network structure of YOLOv5 shown below:

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/74295283/189147031-4999c6ef-0a3d-40f4-a53a-811bfd9d4228.png">
</p>

Yolo do annotation by putting bounding box on detected objects. The annotations format is like following:
(object class ID) (X center) (Y center) (Box width) (Box height)
We are be able to use pre-trained YOLO model to do the automatic detection. But since, our desired classes are not exist in YOLO, we need to train it by our own data set. In order to do that, we need do annotation based on YOLO desired format that mentioned above. There are many different graphical annotation tools available to manually draw the bounding box around the objects and it gives the annotation in the format of YOLO, JSON or PASCAL VOC like Labellmg [2] or Roboflow [3].

In order to train YOLO, we used the drinking waste classification dataset in Kaggle which has 4 different classes (Aluminium, Glass, PET, HDPE)[4]. The positive point of using this data set was that the YOLO annotation format for it is available. Working with this dataset needs some preparation, while a few number of images did not labeled. As a result, the labels and images have been compared and the additional images were removed. 

 Then, based on instruction of training YOLOv5 on custom dataset, the model has been trained and the best weighs for the trained model has been downloaded and stored.

## YOLO on Kaggle data set

The Kaggle data set contains 

## Links and refrences
[1] Li, Zhuang, et al. "A two-stage industrial defect detection framework based on improved-yolov5 and optimized-inception-resnetv2 models." Applied Sciences 12.2 (2022): 834.

[2] [How to download and use labellmg](https://github.com/heartexlabs/labelImg)

[3] [How to use Roboflow](https://app.roboflow.com/)

[4] [Kaggle dataset](https://www.kaggle.com/datasets/arkadiyhacks/drinking-waste-classification)
