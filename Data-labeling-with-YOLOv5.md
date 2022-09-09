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

The Kaggle data set contains 4811 images in 4 Aluminium, Glass, PET and HDPE classes. We use this data set to customize the YOLO algorithm weights based on some related category of images with our own dataset. The code is available in link [5]. In this code, after it clone with YOLO's github, it uses Roboflow to make our dataset in YOLOv5 format. Roboflow also gives us this possibility to annotate raw images. In order to use Roboflow you need to:
1. make an account in Roboflow website,
2. Upload your images, their labels and a text file contains the name and number of classes,
3. Decide about the train, validation and test split percentage.
4. Resize or drop images,
5. Do the augmentation,
6. Finally, generate the yolo version of your data set. 

In our study:
*  The 70% of images (3.3K images) placed in training set and 30% of them separated as a validation and test sets (951 images for validation set and 471 images for test set). 
* The images resized into 416x416 pixels. 
* In order to augmenting images, the rotation of 90&deg; clockwise and counter clockwise, &plusmn;15% vertical and horizontal shearing and 32% zoom in have been applied. 

In the end Roboflow generate a URL key, which you can use it in YOLO model in colab and replace it with the example that written into the code in link [5] and start to train the model. Here we train our model with batch size 16 in 100 epochs and it takes 2.518 hours to finish training process. In the following the performance of the network is illustrated:
<p align="center">
 <img width="800" src="https://user-images.githubusercontent.com/74295283/189362155-7057b706-9f64-4458-9ed6-ef753b54ec13.png">
</p>



 Roboflow can also do training by itself. After clicking train the model icon in the web page, it start to do training and it takes time to finish the training procedure. When the training has been finished, it gives you this opportunity to upload a non-seen image and it put bounding box on it and label it automatically. 

## Links and references
[1] Li, Zhuang, et al. "A two-stage industrial defect detection framework based on improved-yolov5 and optimized-inception-resnetv2 models." Applied Sciences 12.2 (2022): 834.

[2] [How to download and use labellmg](https://github.com/heartexlabs/labelImg)

[3] [How to use Roboflow](https://app.roboflow.com/)

[4] [Kaggle dataset](https://www.kaggle.com/datasets/arkadiyhacks/drinking-waste-classification)

[5] [YOLO code](https://colab.research.google.com/github/roboflow-ai/yolov5-custom-training-tutorial/blob/main/yolov5-custom-training.ipynb)
