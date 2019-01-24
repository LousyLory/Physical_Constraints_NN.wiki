Welcome to the Physical_Constraints_NN wiki!

This project explores the effects of adding physical effects to a neural network's training. These effects for now are of two kinds:

(a) Spatial constraint,
(b) Energy constraint.

For now we shall be looking into using *spatial constraint* to induce a *bias* in learning. Several methods can be used to perform such operation. Following are the theory and associated experiments performed:

(a) Define the network function as: f(x,W,b) = x'*W' + b + $$\alpha$$*$L_1$