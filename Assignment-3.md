## Write down the coherence scores,  the 3 hyperparameters and their values, and compare them with each other and with the base line source code values 
  (coherence score = 0.423).

# Question: What you learned from this ICP?
I learnt the effect of tuning the various hyperparameters on deriving topics and the keywords for respective topics, the similarity score between the reviews and their respective topics based on the keywords and the coherence score. The interplay between the hyperparameters plays a crucial role in computing the coherence score for a particular document. 

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/Question%202%20c/Comparison%20table.JPG?raw=true)

Question: ICP description what was the task you were performing.

1. Computing the coherence values using a different set of parameters in each run.
2. ANALYSIS 1: Changing the hyperparameters for a) number of topics b)number of passes c) alpha
3. ANALYSIS 2: Recording the coherence score for each run
4. ANALYSIS 3: LDA visualization for each run
5. Comparison of the coherence values from, each run with the baseline score.

# Question: Result

From the above table we can deduce the following results:
1. As the number of topics are reduced the coherence score decreases.
2. Increasing the number of passes and setting the alpha value to symmetric yields a higher coherence score as observed in the 3rd and 4th run.
3. The optimum number of topics to get the highest coherence score was 6 including the hyperparameters where alphas are set to auto and the number of passes is set 20. An 8% improvement is recorded 0.498 as compared to the baseline score of 0.42.
4. Increasing the number of topics after 6 didn't show a significant increase in the coherent score.
5. Lesser the number of topics least is the coherence value as observed in the 3rd Run.
6. The optimum number of passes were found to be 20. Increasing the number of passes beyond 20 decreased the coherence score.
7. As compared to the source code baseline score of 0.42, increasing the number of topics up to 10 and the number of passes up to 25 gave a higher coherence score in the range of 0.44 to 0.46, except for the 5th run having a number of topics 3, passes 10 and alpha value = 0.01.
8) A higher alpha value will give a higher coherence score since it will be more document focussed.