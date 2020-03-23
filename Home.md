## Python - Deep Learning ICP1
Author: Vandith Thotla

In this lesson, we are going to have an introduction to Deep Learning programming on Keras. Before that, we will introduce some of the applications of Deep Learning in the area of vision and NLP.

Programming essentials: Keras Basics Source 

In-class programming:
1. Use the use case in the class: a. Add more Dense layers to the existing code and check how the accuracy changes.

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1a_1.png)

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1a_2.png)

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1a_3.png)

2. Change the data source to the Breast Cancer dataset * available in the source folder and make the required changes.

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1b_1.png)

3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code is given below). fromsklearn.preprocessing importStandardScalersc =StandardScaler()

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1b_1.png)

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1b_2.png)

4. Try new different optimizers and report the accuracy for each one. Breast Cancer dataset is designated to predict if a patient has Malignant (M) or Benign = Bcancer.

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1b_2.png)

![](https://github.com/thotla-vandith/CS5590-DeepLearning/blob/master/Lesson1/1b_3.png)

