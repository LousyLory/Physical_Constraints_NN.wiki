Welcome to the Physical_Constraints_NN wiki!

This project explores the effects of adding physical effects to a neural network's training. These effects for now are of two kinds:

(a) Spatial constraint,
(b) Energy constraint.

For now we shall be looking into using *spatial constraint* to induce a *bias* in learning. Several methods can be used to perform such operation. Following are the theory and associated experiments performed:

(a) Define the network function as: f(x,W,b) = x'*W' + b + $\alpha$ * $L_1$. Thus only the forward pas is affected. The results for comparison are:
              1. For $\alpha$ == 0, the network is in its default form. The resultant fully connected filters are:  ![image_without_spat]([https://github.com/LousyLory/Physical_Constraints_NN/blob/master/outputs/model1_modified_0.0W1.pdf])