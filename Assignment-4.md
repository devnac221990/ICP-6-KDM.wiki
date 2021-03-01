# Question: Justify your selection of 3 hyperparameters and their respective values in each of these runs. 

Description: I selected the following hyperparameters for this ICP.
a) Number of topics
b) Number of passes
c) Alpha

# Question: ICP description what was the task you were performing.

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/Question%202%20c/Comparison%20table.JPG?raw=true)

As per the references, I studied online I came across these three parameters to be affecting the LDA model. 
1) Number Of Topics
* The number of topics has a significant effect on the coherence score 
* The coherence score seems to keep increasing with the number of topics, I wanted to pick up a model that gave the highest C_v score before it started dropping or flattening. 
* I used a range of number of topics from 3 to 10
* Using the values in the range of 4 - 10 for the number of topics gave me a higher coherence score as compared to a lesser number of topics below or above this range. One of the examples is the 5th run where the coherence score computed was the least.

2) Number of passes 

Since the passes control how often the model is getting trained on the entire corpus (set in the range of 10 - 25). It is essential to set the number of passes high enough. Each time the pass occurs we repeat a particular loop over each document. 
The optimum number of passes I found during the hands-on work on this ICP was 20. It gave me the best coherence score.

3) Alpha Score
The alpha model can be set to symmetric where the symmetric score is calculated in genism by dividing 1.0/number of topics. Alpha can be set to 'symmetric’, ‘asymmetric’, or ‘auto’. For ‘auto’, the model automatically learns the best values for the hyperparameters as it is trained on more and more data. The trade-off is that ‘auto’ takes longer to compute than ‘symmetric’ or ‘asymmetric’. The default for alpha is a symmetric distribution of 1 divided by the number of topics. Auto takes longer to run than asymmetric and symmetric.

# Question: Result 
Topic Coherence is an important factor to decide and judge how good a given topic model is
Topic coherence provides a convenient measure to judge how good a given topic model is. In my experience, the topic coherence score is very helpful.

# 1st RUN
In the first run the hyperparameters are set as follows:

Number of topics: 7 to check the number of topics their individual importance depending on the space and overlap in the quadrant
Number of passes: 15 - to start with number of passes 15 and gradually increase or decrease based on the result obtained
Alpha value: auto - since it automatically learns the best values for the hyperparameters.

The coherence score received is 0.45

# 2nd RUN
In the first run the hyperparameters are set as follows:

Number of topics: since there was an overlap in 7 topics decreased the number of topics to 5 and check the intertopic distance and overlap in the quadrant.
Number of passes: 18 - increased the number of passes from 15  to 18 
Alpha value: 0.1 - to get a more focussed result.

The coherence score received is 0.44

# 3rd RUN
In the first run the hyperparameters are set as follows:

Number of topics: since there was no significant change in the coherence score the number of topics was changed to 8 and lda model was computed.
Number of passes: 18 - increased the number of passes from  18 to 20
Alpha value: symmetric to see the effect on lda model topic and keyword similarity and coherence score.

The coherence score received is 0.45

# 4th RUN

Number of topics: since there was no significant change in the coherence score the number of topics was changed to 4 and lda model was computed.
Number of passes: 22 - increased the number of passes 
Alpha value: auto to see the effect on lda model topic and keyword similarity and coherence score.

The coherence score received is 0.46 

# 5th RUN

Number of topics: 3 since there was no significant change in the coherence score the number of topics was reduced to 3 and lda model was computed.
Number of passes: 10 - decreased the number of passes 
Alpha value: 0.01 and check the effect on lda model topic and keyword similarity and coherence score.

The coherence score received is the lowest 0.36

# 6th RUN 
Number of topics: 10 lda model was computed.
Number of passes: 15 - increased the number of passes
Alpha value: symmetric 1.0/10 = 0.1 to see the effect on lda model topic and keyword similarity and coherence score.

The coherence score received is 0.45
# 7th RUN, 8th RUN
Number of topics: 8 and 7 
Number of passes: 20 and 25 - increased the number of passes from  18 
Alpha value: auto to check the effect on lda model topic and keyword similarity and coherence score.

The coherence score received is 0.46 and 0.44

# 9th RUN

Number of topics: 6
Number of passes: 20 
Alpha value: auto


These set of hyperparameters computed the best coherence score of 50% coherence as compared to the baseline score of 42%. The optimum values found are from the 9th run.

The coherence score received is 0.50 (50%).




