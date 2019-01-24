Welcome to the Physical_Constraints_NN wiki!

This project explores the effects of adding physical effects to a neural network's training. These effects for now are of two kinds:

(a) Spatial constraint,
(b) Energy constraint.

----

For now we shall be looking into using *spatial constraint* to induce a *bias* in learning. Several methods can be used to perform such operation. Following are the theory and associated experiments performed:

(a) Define the network function as: 

$f(x,W,b) = x'*W' + b + \alpha * L_1.$

Thus only the forward pass is affected. The results for comparison are:
              1. For $\alpha$ == 0, the network is in its default form. The resultant fully connected filters are: ![image1](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/model1_modified_0.0W1.png).
              2. For $\alpha$ == 0.5, the network starts to show a bias towards regional learning. Although one might notice the introduction of some random filter weights. The resultant fully connected filters are: ![image2](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/model1_modified_0.5W1.png).
              3. For $\alpha$ == 0.9, the network shows strong bias towards regional learning. The number of random filter weights have increased considerably. The resultant fully connected filters are: ![image3](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/model1_modified_0.9W1.png).

The plots for training and validation for each (1 through 3) are shown in the following figure respectively:
1. ![image4](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/train_accuracy_plot_modified_0.0.png).
2. ![image5](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/train_accuracy_plot_modified_0.5.png).
3. ![image6](https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/train_accuracy_plot_modified_0.9.png).