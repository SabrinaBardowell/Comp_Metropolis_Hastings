# Comp_Metropolis_Hastings

I will compare the parameter sampling of the Metropolis Hastings Algorithm  vs the Gradient Descent Sampler.

Can I add latex formatting? $f(x) = \frac{a}{x}$
Haha, totally

-Mock up a simple dataset and covariance matrix
--Construct a multiparameter model for the dataset
--Do three different calculations
--1) Brute force grid sampling
$M(x|A,B) = Ax +Blog(x)$
--Trying to find the best fit
$-log(liklihood) = 0.5 (M-D) cov^-1(M-D)^T$
(this assumes gaussian, we want to minimize it)
--Creat a grid of A and B values, try every single value to find the minimum

Step 2) Metropolis Hastings
-Code metroplolis hatings sampler
--Python has a built in sampler, compare and contrast

Step 3) Optional
-Gradient descent sampler
-Or could do hamiltonian descent

## Dataset
-test case: Take some curve (3rd order polynomial) and add noise
--For each point use a gaussian noise model w std 10% the magnitude of the point
--Use random number generator
---sanity check, use curvefit, give it the data and the covariance matrix you made from the gaussian noise
--Seven parameter model and data ector with covariance from sneh