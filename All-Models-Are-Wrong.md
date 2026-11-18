# All Models Are Wrong

**Statistician George Box stated "All models are wrong" in 1976 which he extended to the more famous "All models are wrong but some are useful" in 1979.  At that time, Artificial Intelligence (AI) existed only in science fiction. Today, AI exists that exceeds the capabilities depicted in many works of fiction that preceded George, such as _Star Trek_ series (1966-69). It is difficult to get through a day without hearing concerns raised in conversation and the media without touching on societal challenge that the rise of AI presents. This page will focus on two concerns: 1) AI models being wrong, and 2) Availability of AI hindering development of Engineers.** 

## My AI Journey

My first hand's on work with AI was in ~1995 when I took a class on Artificial Neural Networks (ANN) during grad school. For the class final project I chose to create and train a multilayer tan-sigmoid network using a first principles dynamic simulator as the training data source.  I was by no means the first to do this, but it is where I started my journey in what now referred to in the AI space as "surrogate modeling" or "hybrid modeling". 

I completed the ANN class and among other things concluded that the technique used were more accurately described as non-linear regression, and that "Neural" was a marketing term implying "thought" rather than an accurate functional description.  Once the parameters \{ $w_i$, $b$ \} have been regressed (i.e., "trained"), calculating the output, $y$, from the inputs, $x_i$, for a tan-sigmoid ANN node function, $y = \text{tansig}\left(\sum_i w_i x_i + b\right)$, has no more aspect of "thought" than a simple linear regression, $y = \sum_i w_i x_i + b$, does.  Both are models fit to data, but neither has an understanding of the underlying physics, and neither can reliably extrapolate beyond the region of data they were regressed with. While "Neural Net", " Machine Learning", and "Artificial Intelligence" terms have been around for decades, it has only been in the 2020s where some instances of these technologies have reached a level of sophistication where "thought", or at least a convincing illusion of "thought", has become a reality visible to the public.

My doctoral work "Order Reduction of Nonlinear Dynamic Models by Subspace Identification and Stepwise Regression", 1999, utilized many existing techniques that are used widely in Machine Learning (ML) 

Thesis piece | Home discipline then | Where it falls now | Modern descendants
-- | -- | -- | --
Subspace identification | System identification (control theory) | Learning a linear dynamic model from data; supervised machine learning in all but name | Dynamic mode decomposition, Koopman methods, state-space and recurrent neural networks
Key set factor analysis | Chemometrics | Unsupervised learning: feature selection built on factor analysis/PCA | Sparse sensor placement, PCA-based feature selection
Stepwise regression for nonlinear terms | Classical statistics | Feature selection and model-structure selection | LASSO and sparse regression, notably SINDy (sparse identification of nonlinear dynamics, 2016)
Training on rigorous simulator data | Model reduction | Surrogate modeling | Neural surrogates, physics-informed machine learning
Singular Value Decomposition (SVD)-based measurement selection (scoring candidates by content in the unmeasured state space, penalizing content outside the model) | Linear algebra / observability analysis (control theory) | Greedy feature selection and optimal experimental design, with residual-subspace checking for model-order control | Orthogonal matching pursuit, QR-pivoting sensor placement, reconstruction-error novelty detection

I did not invent any of the base techniques in the table above, my contributions were on how to use them together to address a specific industrial modeling.  The existing libraries I leveraged as a grad student were in Matlab, as well as the code for my contributions. Those libraries have long since become available in other platform libraries, most notably Python (e.g., numpy and scipy) often called by current AI LLMs when given prompts to solve mathematical problems.

My subsequent industrial career focused on Real Time Optimization (RTO) and Model Predicted Control (MPC), the foundations of which are physics-based modeling for RTO and empirical modeling for MPC.  Since RTO solutions are implemented through DMC, a significant part of an RTO model project is cross-validation of the two models. Validation screenings inevitably identified relationships where the two models disagreed that needed to be harmonized for the RTO + MPC application to function correctly. The process unit team had to apply their different perspectives and critical thinking to determine which of the two models was wrong, and sometimes it was both models.  The following examples will define a process team of two, an engineer and a board operator for illustrative purposes, but the team may have many more participants since their are multiple shifts of operators and many engineering disciplines involved in the unit workflows.

Entity | Model Type
--|--
RTO Application | Physics-based Model: Configured during RTO project to reflect operation in the normal operating window. Does not need to be updated post-validation unless the process changes in such a way that the physics-based model assumptions no longer hold.
MPC Application| Empirical Model: identified from plant test data collected during an MPC project.  Does not automatically update if process changes significantly post-project -- requires revamp project.
Process Engineer | Mental Model: textbook knowledge and periodic performance monitoring
Board Operator | Mental Model: procedural knowledge and continuous close observation from frequently directly adjusting the process (i.e., feedback control)

### Model Cross Validation Example 1

Binary Distillation Column with fixed setpoints on Bottom Section Tray Temperature (cascade to reboiler steam valve), Reflux Rate, and Tower Top Pressure (partially flooded condenser cascade with to overhead liquid product valve)
- Effect of increasing reflux on overhead product purity
  - Tower 1
    - Engineer, Operator, MPC, and RTO all indicates overhead product impurity decrease
    - All four models agree and validation has passed with no follow-ups. This is also how a binary distillation tower should function if everything is working correctly.
  - Tower 2
    - MPC is experiencing stability problems and Operator indicates overhead impurity increases, but RTO and Engineer still indicate it should decrease. Engineer raises that unit has been up continuously for 8 years, next maintenance turnaround is 6 months away, and that tower DP has grown over last 6 years according to the long-term unit monitoring trends, and that growth has been accelerating over the last few months.
      - The 4 models do not agree, and each is bringing different clues useful for troubleshooting.
      - Tower trays may have accumulated fouling or damage during the last 6 years. Increasing fractionation intensity may be pushing the tower into tray flooding
  - Tower 3
    - Operator indicates overhead impurity gets worse and MPC has been less stable since debottlenecking initiative increased unit throughput by 5% last month
      - Higher throughput at fixed reflux and tray temperature increases reboiler duty enough that operation is now in the flooding or foaming regime

## Case for Urgency

## Models have Always Been Wrong

## Critical Thinking Required

## Cultivating Your Mental Model

## Responsible AI Use Can't Exist Without Ongoing Validation

## References

- Box, G. E. P. (1976). [Science and statistics](https://doi.org/10.1080/01621459.1976.10480949). Journal of the American Statistical Association, 71(356), 791–799. 
- Box, G. E. P. (1979). [Robustness in the strategy of scientific model building](https://doi.org/10.1016/B978-0-12-438150-6.50018-2). In R. L. Launer & G. N. Wilkinson (Eds.), Robustness in Statistics (pp. 201–236). Academic Press. 
