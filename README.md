[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/58HShPQN)
# STUDY ON HAPPINESS FACTORS

## LHMT Group

## Group Members

1. Taing Michel @LeHibouMT H00448966
2. Porry Quentin @quentinp23 H00445721
3. Senant Augustin @AugustinSenant H00449338
4. Tellechea Adrien @AdrienTellechea H00450706

## Research objectives: Our environment and living conditions determine our degree of happiness

<p align="justify"> Many philosophes tried to find and describe how to achieve happiness, but what if despite being a mental state, external and physical environment could be the key to achieve it ? That is why we are studying how those external factors such as living conditions and the weather could affect our mental wellbeing so that we may improve more efficiently the mental state of people in a society where suicide was the leading cause of death among 15-29 in 2019. </p>

Our hypothesis is that happiness is related to all factors below :
* living conditions (such as life expectancy, GDP...)
* environment (such as the weather, air quality, humidity...)
* social and public policy (such as freedom, social support...)

Our problems are :
* proving that those factors actually affect our happiness
* determining how much each factor accounts for our happiness

> [!NOTE]
> What are the questions you are trying to answer? What are the goals of your project?
<p align="justify">This project's purpose is to understand more thoroughly our happiness, how our happiness is related to our environment and living conditions and use its result to improve it overall, we have a neutral position as we neither condemn nor promote any country, policy or political party but we condemn any misuse of our data to pressure any population.</p>

### Milestones

> [!NOTE]
> Create a bullet list of the key milestones for your project. Discuss these with your group. You may need to update these as the project progresses.
* Finding our subject and two datasets (happiness and weather) to work on
* Cleaning up the two datasets
* Filling missing data
* Merging the two datasets
* Make clustering
* Apply decision tree algorithm
* Apply neural networks algorithm

## Findings Report

### Datasets

Happiness datasets : https://www.kaggle.com/code/nikitagrec/geography-of-happiness-map-visualization

Weather dataset : https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository

#### Datasets description
<p align="justify"> Happiness dataset is actually 5 separated datasets, each for a different year from 2015 to 2019.
Some columns changed name from one year to another, and some data are missing for certain periods. Those data are from public reports "World Happiness Report" made with the Gallup World Poll and released under the license CC BY-SA 4.0.
It contains information such as the GDP per capita, perception of corruption, generosity, freedom and life expectancy.</p>

<p align="justify">Weather dataset provides over 40+ features including temperature, wind, pressure, precipitation, humidity, visibility, air quality measurements and more, also there is no missing data. We reduced the number of features to use only suitable data for happiness and made a mean of many features to merge this dataset with happiness dataset. This was released under the license CC BY-SA 4.0. </p>

#### Datasets examples
For happiness dataset, in 2015, for Switzerland :
- Overall rank : 1
- Score : 8

Impact score of factors compared to a Dystopia (relative score compared to the worst) :
- Standard Error : 0.03411
- GDP per capita : 1.39651
- Family : 1.34951
- Healthy life expectancy : 0.94143
- Freedom : 0.66557
- Perception of corruption : 0.41978
- Generosity : 0.29678
- Dystopia Residual : 2.51738

For weather dataset, for Switzerland too :
- Average temperature : 15.36
- Humidity : 91.68
- Average air Quality : 1.68
- Average day time : 12.03
- Average condition : 1.6

#### Datasets exploration

##### Happiness

Histogram for Happiness dataset :
![Histogram for Happiness dataset](Images/happiness_stats.png)

Scatter plot for Happiness dataset :
![Scatter plot for Happiness dataset](Images/happiness_scatter.png)

Comment :
<p align="justify">We have a normal distribution for most of those columns and also see a linear function into the scatter plot so we may deduce a correlation between those data.</p>

Cleaning happiness dataset :
![notebook happiness](notebooks/Explore_Happiness_Dataset.ipynb)
- add year column to all five datasets
- rename columns so that each feature has the same name for all years
- drop unused columns
- Merge all


##### Weather

Histogram for Weather dataset :
![Histogram for Weather dataset](Images/weather_stats.png)

Scatter plot for Weather dataset :
![Scatter plot for Weather dataset](Images/weather_scatter.png)

Comment :
<p align="justify">We have a random distribution, and there seems to be no correlation between those data</p>

Cleaning Weather dataset :
![notebook weather](notebooks/Explore_Weather_Dataset.ipynb)
- extract relevant columns
- reformat time data to calculate daytime
- reformat condition data into numerical value
- create a new dataset with means value for each country for each column
- Merge all

splitting : 
![table_splitting](Images/Nb_examples.png)

### Clustering

#### a.

<p align="justify">This time, we will apply the clustering method to highlight groups of countries based on their scores, first according to Healthy Life Expectancy, and then according to GDP per capita. We expect to have six clusters of points, each corresponding to the six scores assigned to a country.</p>

#### b.

We will use the K-means algorithm. 
![Clustering](notebooks/Clustering.ipynb)

#### c.

##### table_clustering for Healthy life expectancy (k=6)

![clustering_hl](Images/clustering_hl.png)

##### table_clustering for GDP per capita (k=6)

![clustering_GDP](Images/clustering_GDP.png)

##### table_clustering comparison for GDP per capita (k=5 and k=7)
![clustering_GDP_comparison](Images/clustering_GDP_comparison.png)

#### d.

<p align="justify">The use of homogeneity score and completeness score is not very meaningful because the data is easily clusterable. However, it helps visually assess whether the model is correct or not.The metrics inertia(not for us) and silhouette score, which are used for the choice of k (see next question), are interesting metrics in themselves.</p>

![Table of metrics](Images/table_clustering.png)

#### e.

<p align="justify">The most important hyperparameter is the number of clusters, k, which is set at the beginning of the clustering. To determine the best k, we used the calculation of inertia, followed by silhouette_score, and finally visualization.</p>

#### f. 

<p align="justify">Clustering is not very suitable for our project. Firstly, it would be more interesting to use clustering on scores with non-integer values, which would allow for the creation of meaningful classes than on our dataset. Linear or logistic regression models would be more relevant here.</p>

<p align="justify">Furthermore, while our classification works for certain features like Healthy Life Expectancy or Freedom, it is not the case for others, as evidenced by the example of GDP per capita, which creates too few classes or incorrect classes depending on the chosen number of clusters.</p>

### Decision Trees
#### Input features
As input, we use every data from the dataset, except the country or region, the average condition, the year, the overall rank and the score.

![data2](Images/data2.PNG)

#### Output features
The score of happiness that we will then try to predict based on the features of the data2 table.

#### Decision tree model used
We used 3 algorithms:
  -DecisionTreeClassifier
  -DecisionTreeRegressor
  -RandomForestClassifier

Notebook where we use these algorithms:
![notebook decision trees](notebooks/Decision_Trees.ipynb)

#### Visualizations

The model that worked the best was the RandomForestClassifier, which produces a set of trees. 
Here is one of them:
![One of the tree of RandomForestClassifier](Images/best_performing_tree.PNG)

And this is the confusion matrix of the set:
![RandomForestClassifier confusion matrix](Images/best_performing_tree_confusion_matrix.PNG)

#### Table of performances 

Here is the table of the performances of the various algorithms we used:
![Table of performances](Images/performance_table.PNG)


#### Hyperparameters variations

To try and optimize our best decision tree algorithm, we tried differents combinations as you can see below:
![Hyperparameters variations](Images/hyperparameters.PNG)

These variations did not result in an improvment of the performances, in this case.

#### Conclusions

From what we have seen and the results we found, each and every model we used can be considered effective, but particularly the RandomForestClassifier. Our algorithms might have helped discerning patterns and relationships between different features and the overall rank/score.

Furthemore, from the way we made the hyperparameters vary, we did not obtain sgnificant improvments, and in the case of the RandomForestClassifier algorithm, it even produced a downgrade. This can be explained by the fact that some features may not have a big impact on the final result or simply the default parameters were sufficient.



### Neural Networks
#### a.
<p align="justify">In this section, we first load the dataset and create the inputs features and output label.  
Just for the Multilayer Perceptron Classifier, because it is a classifier the input features are all the attributes of the dataset without ‘Country or region’, ‘averageCondition’, ‘Year’,  ‘Overall rank’ and ‘Score’.    
The input features are all the attributes of the dataset without ‘Country or region’, ‘averageCondition’, ‘Year’ and ‘Score’. They are not input features because they are not enough correlated with the attribute to predict. Here is a summary of all input features: </p>

![Summary of all input features (1)](Images/Features_summary_1.png)

![Summary of all input features (2)](Images/Features_summary_2.png)

<p align="justify">The output label is ‘Score’, it represents the score of happiness of each country.</p>   
    
<p align="justify">We want to predict the happiness score. So we will create, train on training set and evaluate on test set some neural networks models and finally fine-tune these models to gain the best performances.</p>

#### b.
We implement 5 different neural networks:
- Perceptron with 'alpha': 0.0001, 'fit_intercept': False, 'max_iter': 100, 'penalty': None, 'random_state': 42, 'shuffle': True and 'tol': 0.001)
- Multilayer Perceptron using MLPClassifier with solver='lbfgs', alpha=1e-5, early_stopping=True, hidden_layer_sizes=(10,) and random_state=42.
- A neural network with 3 layers:
	- RelU activation function with 300 neurons
  - RelU activation function with 100 neurons
  - Softmax activation function with 10 neurons
- A neural network with 5 layers:
	- RelU activation function with 300 neurons
  - RelU activation function with 100 neurons
  - RelU activation function with 200 neurons
  - RelU activation function with 100 neurons
  - Softmax activation function with 17 neurons
- A neural network with 4 layers:
	- RelU activation function with 300 neurons
  - RelU activation function with 200 neurons
  - a Dropout layer
  - Softmax activation function with 17 neurons

All neural networks uses "sparse_categorical_crossentropy" as loss, Stochastic Gradient Descent as optimizer and accuracy as metrics.   
  
All implementation can be found here:   
![Perceptrons and NN notebook](notebooks/Perceptrons_and_neural_networks_modeling.ipynb)

#### c.
<p align="justify">Our best performing neural network is the multilayers perceptron. So, we plot a confusion matrix to see the predictions of the model and a classification report to see precision, recall, f1 score and support for each class : </p>

![Confusion matrix MLP](Images/Confusion_matrix_MLP.png)

![Classification report MLP](Images/Classification_report_MLP.png)

<p align="justify">As you can see in the confusion matrix, the multilayer perceptron made a good prediction in most cases. Six bad predictions were made, four where 3 expected, 5 where 4 expected and 5 where 6.  
In the classification report, we can see for example the precision of the model predicting a class.</p>

#### d.
Table of performance results (on test set):  
![Table of results](Images/Table_of_results.png)

#### e.
<p align="justify">We run a research for the best hyperparameters for three different neural networks.  
Trying to increase the performance of our model we run a GridSearch on the perceptron model, the multilayer perceptron and our neural networks.</p>

<p align="justify">For the perceptron it has not help but neural networks and multilayer perceptron it helps increase the performance a lot. Because we could modify several different parameters: preprocessing, model architecture and hyperparameters, the performance of our neural network increases. To find the best combination between all possibilities, we try one by one different combination. 
At first, to find the best hyperparameter for the model we try to implement a Grid Search but do not succeed. And so, to do it we try different combinations of model architecture (number of layers, number of neurones) and hyperparameters (optimizer, loss, learning_rate …).</p>

#### f.
<p align="justify">Conclusion about neural networks algorithms.  
According to information in previous points, we can say that neural networks algorithms suited well our topic. The accuracy of 75% for our second best algorithm and 81% for our best model bear witness to this.
Concerning our best algorithm, the multilayer perceptron, it exhibited a strong ability to capture patterns and relationships within the data, as can be seen by high accuracy, precision, recall, and F1-score metrics. Also, the multilayer perceptron's ability to learn non-linear relationships and its flexibility made it especially beneficial for our task.</p>

Conclusion on the distributions of our data.  
<p align="justify">Our task and the distributions of our data, which were not easy because of some attributes that weren’t much correlate to the attribute to predict, helped but also hindered performance. By the fact that we don’t have tones of data, and some attributes are averages and not the exact data we can say that our data have in some ways helped neural network algorithms, but have hindered in other.</p>

Conclusion on hyperparameter variations.  
<p align="justify">Hyperparameter variations mainly helped performance. The models' convergence and overall accuracy were impacted by adjustments to hyperparameters, such as the number of hidden layers, of neurones,  the optimizer … This happened because in order to model the data correctly, it is necessary to create models adapted to the architecture and configuration of the data, as well as adjust the hyperparameters.  
However, it is always necessary to pay attention to hyperparameters variations because neural networks are sensitive to it, and overfitting can quickly appear.</p>
  
  
### Conclusion
<!-- Final conclusions regarding your initial objectives -->
<p align="justify">After reflecting on our result, we concluded that the living conditions and the weather do have some influence on happiness, the weather's impact seems less relevant than living conditions. But it is important to note that our weather data can be somewhat incomplete as it doesn't cover the whole year and not accurate as we used mean values, our model ignores the repartition of the real weather data.
We also tried different modelling approaches on the test set, thus obtaining different results and accuracy. The multilayer perceptron gave the best fiability, and the best decision tree was the RandomForestClassifier.
Moreover, we could argue that the happiness data are from poll and so is subjective, but so is our own happiness. </p>

### References
<p align="justify">
F21DL courses, labs and tutorials  
  
https://scikit-learn.org/stable/modules/generated/sklearn.metrics.completeness_score.html  
  
https://scikit-learn.org/stable/modules/generated/sklearn.metrics.homogeneity_score.html  

https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ConfusionMatrixDisplay.html  

https://scikit-learn.org/stable/modules/neural_networks_supervised.html  

https://machinelearningmastery.com/dropout-regularization-deep-learning-models-keras/  

https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html  

https://www.kaggle.com/  

  
</p>

