## 1. For which of the following tasks might K-means clustering be a suitable algorithm? Select all that apply.
* From the user usage patterns on a website, figure out what different groups of users exist.(**************SELECT**************)
* Given historical weather records, predict if tomorrow's weather will be sunny or rainy.
* Given a set of news articles from many different news websites, find out what are the main topics covered.(**************SELECT**************)
* Given many emails, you want to determine if they are Spam or Non-Spam emails.
> > > > Give examples of applications of clustering. Unsupervised Learning: Introduction (01:50)

## 2. Suppose we have three cluster centroids μ1=12, μ2=−30 and μ3=42. Furthermore, we have a training example x(i)=−21. * After a cluster assignment step, what will c(i) be?
* c(i)=2 (**************SELECT**************)
* c(i)=3
* c(i) is not assigned
* c(i)=1
> > > > Apply the K-means algorithm to a dataset. K-Means Algorithm (03:39)
## 3. K-means is an iterative algorithm, and two of the following steps are repeatedly carried out in its inner-loop. Which two?
* Randomly initialize the cluster centroids.
* Test on the cross-validation set.
* Move the cluster centroids, where the centroids μk are updated.(**************SELECT**************)
* The cluster assignment step, where the parameters c(i) are updated.(**************SELECT**************)
> > > > Explain the steps of the K-means algorithm at a high level. K-Means Algorithm (00:27)

## 4. Suppose you have an unlabeled dataset {x(1),…,x(m)}. You run K-means with 50 different random initializations, and obtain 50 different clusterings of the data. What is the recommended way for choosing which one of these 50 clusterings to use?
* For each of the clusterings, compute 1m∑i=1m||x(i)−μc(i)||2, and pick the one that minimizes this. (**************SELECT**************)
* The answer is ambiguous, and there is no good way of choosing.
* Always pick the final (50th) clustering found, since by that time it is more likely to have converged to a good solution.
* The only way to do so is if we also have labels y(i) for our data.
> > > > Use multiple random initializations to mitigate the local optima problem. Random Initialization (05:22)

## Which of the following statements are true? Select all that apply.
* Since K-Means is an unsupervised learning algorithm, it cannot overfit the data, and thus it is always better to have as large a number of clusters as is computationally feasible.
* If we are worried about K-means getting stuck in bad local optima, one way to ameliorate (reduce) this problem is if we try using multiple random initializations.(**************SELECT**************)
* The standard way of initializing K-means is setting μ1=⋯=μk to be equal to a vector of zeros.
* For some datasets, the "right" or "correct" value of K (the number of clusters) can be ambiguous, and hard even for a human expert looking carefully at the data to decide.(**************SELECT**************)
> > > > Recognize that the training examples can be used as initialization points for K-means.
       Random Initialization (00:39)
> > > > Use multiple random initializations to mitigate the local optima problem.
       Random Initialization (05:22)
> > > > Use the Elbow method to choose the number of clusters.
      Choosing the Number of Clusters (01:32)


***
Question Responses

    Question 1 correct
    Question 2 correct
    Question 3 correct
    Question 4 correct
    Question 5 correct
