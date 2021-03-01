# Question In your opinion, for each of these 3 hyperparameters what is the best value and why?  

Description: After running a set of 10 runs for lda model, I learnt how to tune the hyperparameters and the role of each of these parameters on the final result of computing a higher coherence value.  

The best value for the number of topics is 5 since having a higher number of topics above 5 results in greater overlap and clustering between topics, but when the number of topics is set to 5 we can see each of the bubbles separated from each other being no overlap and having a good intertopic distance.

The best value for the number of passes is 20 since decreasing or increasing the number of passes below or above 20 results in decreasing the coherence score and a greater number of passes will result in overfitting of data while training.

The best value for alpha is observed to be auto since in this mode it automatically learns to tune the hyperparameters.

The best result was achieved using the following parameters in the 9th run.
# 9th RUN

Number of topics: 6
Number of passes: 20 
Alpha value: auto


These set of hyperparameters computed the best coherence score of 50% coherence as compared to the baseline score of 42%. The optimum values found are from the 9th run.

The coherence score received is 0.50 (50%).