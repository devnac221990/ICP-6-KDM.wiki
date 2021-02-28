# 2) Run the source code multiple times (7 to 10 times minimum) and in each of these runs do the following:
# a.Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyperparameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. 
# b.Find the coherence score and record it.
# c.Show your pyLDAvis visualization.

# Question: Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyperparameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. 

# Question: what you learned about the ICP?

Description: In this ICP I learnt the importance of tuning the hyperparameters for topic modelling. The three parameters which I have selected for the data analysis task in the LDA model are:
a) number of topics
The number of topics represents that each topic is a combination of keywords and each keyword contributes a certain weightage to the respective topic. In a result of lda model we can see the number of topics and the top n keywords that contribute to the particular topic. 
The weight reflects how important the keyword is to that topic. Increase in the number of topics can increase the overlaps, so we need to have a optimum number of topics for a proper coherence score from the given dataset.
b) the number of passes
The number of passes controls how often we train the model on the entire corpus. It is important to set the number of passes high enough 
c) alpha value - Dirichlet hyperparameter alpha: Document-Topic Density
alpha is the hyperparameter for the mixing proportions, the smaller the alpha value the more fi=ocussed the document will be strongly focussing on the number of topics. The value of alpha can be symmetric and asymmetric. 
the symmetric value is calculated in genism by dividing 1.0/number of topics.

# Question: ICP Description what was the task you were performing.

In this part I chose 3 hyperparameters namely
a) Number of topics
b) Number of passes
c) alpha value

# Run the source code 10 times with change in the value of hyperparameters each time. The alpha value was kept to auto or symmetric where the symmetric value changes with the number of topics. The number of passes is increased and decreased to see the variation in the results. 

# Question: Screenshots that show to show the successful execution of the code after changing the required parameters and the resulting effect on the coherence score.

# 1st RUN

In the first run the hyperparameters are set as follows:
1) Number of topics: 7
2) Number of passes: 15
3) Alpha value: auto

 
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/1st%20run/task%201%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/1st%20run/task%201%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/1st%20run/task%201-2%20coherence%20and%20similarity.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/1st%20run/task%201-3%20lda%20visualization.JPG?raw=true)

# 2nd RUN

In the second run the hyperparameters are set as follows:
1) Number of topics: 5
2) Number of passes: 18
3) Alpha value: 0.1


![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/2nd%20Run/step%201%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/2nd%20Run/step%201%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/2nd%20Run/step%202%20coherence%20score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/2nd%20Run/Step%203%20similarity%20oof%20review.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/2nd%20Run/step%204%20lda%20visulaization.JPG?raw=true)



# 3rd RUN


In the third run the hyperparameters are set as follows:
1) Number of topics: 20
2) Number of passes: 8
3) Alpha value: Symmetric

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/3rd%20Run/task%203-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/3rd%20Run/task%203-1%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/3rd%20Run/task%203%20-2%20coherence%20score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/3rd%20Run/task%203-3%20similairty%20reviews.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/3rd%20Run/task%203-4%20lda%20visulaization.JPG?raw=true)
# 4th RUN

In the fourth run the hyperparameters are set as follows:
1) Number of topics: 4
2) Number of passes: 22
3) Alpha value: auto


![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/4th%20Run/task%204-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/4th%20Run/task%204-1%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/4th%20Run/task%204-2%20coherence%20score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/4th%20Run/task%204-3%20similarity.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/4th%20Run/task%204-4%20lda%20visualization.JPG?raw=true)
# 5th RUN

In the fifth run the hyperparameters are set as follows:
1) Number of topics: 5
2) Number of passes: 18
3) Alpha value: 0.01

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/5th%20Run/task%205-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/5th%20Run/task%205-1%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/5th%20Run/task%205-2%20coherence%20score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/5th%20Run/task%205-3%20similarity.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/5th%20Run/task%205-4%20lda%20visualization.JPG?raw=true)

# 6th RUN

In the sixth run the hyperparameters are set as follows:
1) Number of topics: 10
2) Number of passes: 15
3) Alpha value: symmetric

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/6th%20run/task%206-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/6th%20run/task%206-1%20lda%201.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/6th%20run/task%206-2%20coherence%20score.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/6th%20run/task%206-4%20lda%20visualization.JPG?raw=true)

# 7th RUN

In the seventh run the hyperparameters are set as follows:
1) Number of topics: 8
2) Number of passes: 20
3) Alpha value: symmetric

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/7th%20run/task%207-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/7th%20run/task%207-3%20coherence.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/7th%20run/task%207-5%20lda%20visualization.JPG?raw=true)

# 8th RUN

In the eighth run the hyperparameters are set as follows:
1) Number of topics: 8
2) Number of passes: 20
3) Alpha value: symmetric

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/8th%20run/task%208-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/8th%20run/task%208-3%20coherence.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/8th%20run/task%208-5%20lda%20visulaization.JPG?raw=true)

# 9th RUN

In the Ninth run the hyperparameters are set as follows:
1) Number of topics: 6
2) Number of passes: 20
3) Alpha value: auto

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/9th%20run/task%209-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/9th%20run/task%209-2%20coherence.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/9th%20run/task%209-4%20lda%20visualization.JPG?raw=true)

# 10th RUN

In the 10th run the hyperparameters are set as follows:
1) Number of topics: 5
2) Number of passes: 25
3) Alpha value: symmetric

![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/10th%20run/task%2010-1%20lda.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/10th%20run/task%2010-3%20coherence.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP-6-KDM/blob/main/Screenshots/Question%202/10th%20run/task%2010-5%20lda%20visualization.JPG?raw=true)
