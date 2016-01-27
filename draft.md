# Notes on paper

* Introduction
    * Abuse of tobacco, alcohol, and illicit drugs cost our nation over 700 billion in crime, healthcare and productivity
    * The current state of monitoring comes from CDC and NIH: national institute of drug abuse
        * they have yearly surveys of teenagers for example
            * Monitoring the Future Survey (MTF)
    * a semi-real time monitoring system has yet to be developed for monitoring the effects of these drugs
        * intention is to complement survey data 
        * first response
        * intervention
    * we propose a heirarchical method of classifying not only related tweets but also subclasses of behavoir such as intention, action, or reflection
    * moreover we also use a active learning approach by using crowdsourcing  amazon mechanical turk to iteratively add more data by using SVM margins  
        * we need to achknolwedge that there will be noise in our signal 
        * http://www.jmlr.org/papers/volume2/tong01a/tong01a.pdf
    * Text classification for automatic detection of alcohol use-related tweets: A feasibility study
        * Using 34563 binary labels they were able to get 94 AUC for alcohol usage
        * after showing it is feasible we extend the work by looking at not only usage but if its the user who admits to the usage and also information like reflecting, casual-immediate, and looking

* Related Worked 
    * monitoring using social media
        * historically in the past we've done flu/depression analysis 
        * primarily on a binary classification level. 
    * active learning
    * crowdsourcing
    * heirarchical classification

* Data 
    * source:
        * we obtained around 800k tweets with 20k users
        * we use a active learning approach to progressively label 6k tweets
        * currently we only build models for the alcohol related tweets and see promissing results
            * simply more data would most likely improve the performance 
            * we use 6k and got, 86AUC while alc papers gets ~90 with 36K tweets

    * features:
        * just as in most typical text classification literature we use tfidf as a baseline
        * we found that we can also train an LDA model on the entire corpus of 800k tweets rather than just the 6k we have labels for
        * on top of LDA topic membership, we tried other features like log(follow,friends,status) along with bucketed time intervals like [morning, noon, afternoon, latenight], day of the week,
        * After including all parameters and feature unions into our hyperparameter gridsearch we found that only tfidf-lda were features that positivly  affect. 

* Modeling
    * hierarchical classification
    * Local Classifier Per Level Approach (http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.183.302&rep=rep1&type=pdf)
    * selected for its simplicity
    * due to the nature of the heirarchical classification we train 3 models for the alcohol branch that was of interest
        * alcohol, firstperson, firstperson_labels
        * Here we report the performance of RF,LR,SVC,
        * and the AUC for the best model we found 

    * active learning and amt
        * in order to propose a pipeline that can improve over time and potentially account for known unknowns, we use SVM active learning to generate requests to produce labels for more data
        * then the data is put 

* Exploratory Analysis 
    * time series
    * one simple analysis we demonstrate is how these states vary with time
    * we recognize that these patterns follow our intuitions and beliefs of alcohol consumption
    * weekends are heavier and that just with text data we can coerse our the time lag aspect of the firstperson level classes such as casual, reflecting, and 

* Conclusion
    * this pipeline and heirarchical classification shows great promise in being able to monitor trends in time
    * given more leaf nodes or etc, we could build more complex models of drug usage
        * cannabis, tobacco
        * underaged drinking using methods of infering latent age variables using twitter data

* Future work
        * for example, to get better performance for leaf nodes, it may be better for parent notes to have more false positives unorder t
    * we look at tweets aggregated by things like gender or location
        * not users level, using these different states we can time latent state models
        * to understand users who are potentially at risk
            * Latent state models 
        * intervention methods could be used
    * we have not looked at graph structures and how they can stengthen our inference 
        * do communities form?
            * (tobacoo paper)
        * can we measure power users and their effect on their network
            * (tobacoo paper)
