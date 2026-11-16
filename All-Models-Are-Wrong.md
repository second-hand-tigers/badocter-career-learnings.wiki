# All Models Are Wrong

**Statistician George Box stated "All models are wrong" in 1976 which he extended to the more famous "All models are wrong but some are useful" in 1979.  At that time, Artificial Intelligence (AI) existed only in science fiction. Today, AI exists that exceeds the capabilities depicted in many works of fiction that preceded George, including the original _Star Trek_ series of 1966-69. It is difficult to get through a day without hearing concerns raised in conversation and the media without touching on societal challenge that the rise of AI presents. This page will focus on two concerns: 1) AI models being wrong, and 2) Availability of AI hindering development of Engineers.** 

## My AI Background

My first hand's on work with AI was in ~1995 when I took a class on Artificial Neural Networks (ANN). For the class final project I chose to create and train a multilayer tan-sigmoid network using a first principals dynamic simulator as the training data source.  I was by no means the first to do this, but it is where I started my journey in what now referred to in the AI space as "surrogate modeling" or "hybrid modeling". 

I completed the ANN class and among other things had concluded that the technique used was more accurately described as non-linear regression method, and that "Neural" was a branding term to capture attention rather than an accurate functional description.

My doctoral work "Order Reduction of Nonlinear Dynamic Models by Subspace Identification and Stepwise Regression", 1999, utilized many existing techniques that are used widely in Machine Learning (ML) 

Thesis piece | Home discipline then | Where it falls now | Modern descendants
-- | -- | -- | --
Subspace identification | System identification (control theory) | Learning a linear dynamic model from data; supervised machine learning in all but name | Dynamic mode decomposition, Koopman methods, state-space and recurrent neural networks
Key set factor analysis | Chemometrics | Unsupervised learning: feature selection built on factor analysis/PCA | Sparse sensor placement, PCA-based feature selection
Stepwise regression for nonlinear terms | Classical statistics | Feature selection and model-structure selection | LASSO and sparse regression, notably SINDy (sparse identification of nonlinear dynamics, 2016)
Training on rigorous simulator data | Model reduction | Surrogate modeling | Neural surrogates, physics-informed machine learning
Singular Value Decomposition (SVD)-based measurement selection (scoring candidates by content in the unmeasured state space, penalizing content outside the model) | Linear algebra / observability analysis (control theory) | Greedy feature selection and optimal experimental design, with residual-subspace checking for model-order control | Orthogonal matching pursuit, QR-pivoting sensor placement, reconstruction-error novelty detection

I did not invent any of the base techniques in the table above, my contributions were on how to use them together to address a specific industrial modeling.  The existing libraries I leveraged as a grad student were in Matlab, as well as the code for my contributions. Those libraries have long since become available in other platform libraries, most notably Python (e.g., numpy and scipy) often called by current AI LLMs when given mathematical prompts. 

## Case for Urgency

## Models have Always Been Wrong

## Critical Thinking Required

## Cultivating Your Mental Model

## Responsible AI Use Can't Exist Without Ongoing Validation

## References

- Box, G. E. P. (1976). [Science and statistics](https://doi.org/10.1080/01621459.1976.10480949). Journal of the American Statistical Association, 71(356), 791–799. 
- Box, G. E. P. (1979). [Robustness in the strategy of scientific model building](https://doi.org/10.1016/B978-0-12-438150-6.50018-2). In R. L. Launer & G. N. Wilkinson (Eds.), Robustness in Statistics (pp. 201–236). Academic Press. 
