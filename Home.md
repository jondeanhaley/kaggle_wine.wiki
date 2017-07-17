Welcome to the kaggle_wine wiki!

Response Transform Selection:

- log(points) transform vs boxcox.  Duan's retransform required for log(points), what is equivalent for boxcox?  Boxcox vs log in SLR and comparison by AIC/BIC/CV RMSE

Feature engineering:

- text to numerical via LDA (TBD # of topics)
- poly(log(points)), justify log(points) as basic predictor
- continentTopFive categorical
- TBD: price cluster categorical (low/med/high)
- TBD: varietal categorical
- sentiment as numerical (integer) or cluster K-means.  TBD: optimal sentiment engine (bing, NRC, etc)

Model Selection:

- narrow candidate pool by forward and backward selection with AIC/BIC
- selection by CV RMSE (goal is prediction)



