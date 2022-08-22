# 1 Introduction

## 1.1 Purpose
Software Requirements describes all the functional and non-functional requirements. It contains functionality, interfaces, and, performance requirements of the software. Also, it contains quality attributes and design constraints of the software.

## 1.2 Scope
The scope of this document is as follows:
- **1.2.1** Defines all of the software requirements arising from special characteristic of the project.
- **1.2.2** Will not describe any design or implementation details. These details will be described in the design phase of the project.
- **1.2.3** Will not impose additional constraints on the software.

## 1.3 Definitions

## 1.4 Overview

# 2 Overall description of requirements
## 2.1 Functional requirements:
- **Functionality**: The software is be able to separate various waste such as Aluminum cans, and plastic based on their colors and types.
- **Labeling**: Data needs to be labeled because we use supervised models which need labels; In order to evaluate the labeling procedure, some statistical metric will be used. 
We need an automatic labeling tool; The manual labeling is time-consuming and expensive. Also there should be a measurement tool to checks if the data are labeled correctly.

- **Metrics parameters**: Based on our business owner demand, we want at least 95% accuracy for all type of classification and at least 98% precision on PET type. We extract the accuracy and precision (or other metrics) by evaluating the trained model. In the end there will be a test set that justify our desired goal in accuracy and precision. We can also plot theses metrics diagram to illustrate the overall performance of our model on classifying each class. As a result, we are be able to recognize the items which our model is most confused about them.
- **Performance**: The artificial stream of waste images is needed to simulating factory environment. The frequency of stream should have the ability to change by user. Inference speed should be less than 100ms. We need to classify objects at least with the rate of 10 Hz.
- **User interface**: We need simple graphical user interface. We must also have demonstrator and monitor.
- **Imaging**: For better result from model training, we need to have Homogenize images. Homogeneity in this case is defined as true color space, size, resolution and format. An unit test is required to evaluate this parameter. Besides, an image enhancer is required to normalize every image based on histogram obtained from all dataset. Also, data augmentation technique helps us to expand our data set. The center of the image has to be clarified by the software, to make this possibility to kick out wastes from the factory line, when it needed. 
- **Anomalies**:  The data monitor must indicate the noisy data, in order to improve our model to recognize the noises. Also we need to define the "others" category in our classes.
- **Model**: Pre-defined deep neural architectures should be recognized and based on our requirements we can use pre-trained versions or train them from scratch.

## 2.2 Non-functional requirements:
The developed system complies with the **ISO 25010** software quality standards in terms of the following factors:
- **Reliability**: The software should perform without failure for a specific number of uses or amount of time. It also should be able to handle the exception cases.
- **Maintainability**: This characteristic represents the degree of effectiveness and efficiency with which a product or system can be modified to improve it, correct it or adapt it to changes in environment, and in requirements. The change to one component should has minimal impact on other components. 
- **Scalability**: The software should have the capability of extending and upgrading in future. There could be new categories of wastes added in our data set and the software should be able to handle them. As a result, we need a continuous integration and continuous deployment (CI/CD). There should be a development, testing, production, and monitoring phases of the software development.
- **Usability**: We need to design a user interface platform.
- **Portability**: The software should have the ability to transfer as an embedded system from one environment to another.
- **Traceability**: Makes the correctness easier and less prone to error
- **Retrainability**: The software should have the ability to re-run the process that generated the previously selected model on a new training set of data.
- **Security**: Degree to which a product or system protects information and data so that persons or other products or systems have the degree of data access appropriate to their types and levels of authorization. 
# 3 Design constraints
- Are there any limitations due to limited resources, programming languages, etc.?
- The memory during inference is less than 2GB.
## 4 Style guidelines
- What are the stylistic conventions to promote code readability?
# 5 Appendix