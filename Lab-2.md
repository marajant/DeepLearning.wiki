## Naive Bayes, SVM and KNN
![Classification](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/classification.png)

### using the [abalone](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/abalone.csv) data set we first dropped sex of the shellfish because was adding no value. Then we split the data into a training and test set. That way we can apply three different classification algorithms to see the performance of each in classifier on this data set. The Naive bayes and SVC classifiers had the best and equivalent scores of 0.9982...

## K-Means

![K-means](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/clustering.png)

### using the [ wine quality](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/winequality-white.csv) data set we applied the K-means classifier to generate clusters of unlabeled data. Then we plotted the clusters so it is easy to visualize as well as using the elbow method to compute the silhouette score. After doing so and tying different values of K, we found that the best K=2 was the optimum number for the best performance.

## Natural Language techniques
![tokenization](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/Q3_Tokenization_lemmetization.PNG)

### Using the NLTK (Naturral Language Tool Kit) and it's word tokenization funnction, we took the given [input file](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/nlp_input.txt) and tokenized it into words. Then we used a Lemmatization function that allowed us to find the roots words of each tokenized word.

![Trigram](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/Q3_Trigrams.PNG)

### Using the NLTK once again we tokenized the input file then used the Ngrams function to create trigrams from the given input file.
 
![Trigram Count](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/Q3_Trigrams.PNG)

### First used a NLTK function to tokenize the input file into sentences. Then we transformed that input into an array. Next we used a function to sort and print out the trigrams that repeated as well as the count of each one. Lastly we took the top ten most repeated trigrams and concatenate them together into one continuous string print it to the screen. 

## Multi-regression 

![regression](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/regression.png)

### using the [basketball](https://github.com/marajant/DeepLearning/blob/master/Lab2/Documentation/basketball_csv.csv) data set we created. We applied the regression algorithm and gathered its performance which was indicated by the error R^2 and the RMSE. The data set came pretty clean since it was created in turn providing great performance and leaving no need to EDA. 