**Documentation**

_**Preprocessing:**_

All of the below methods are thoroughly commented in the code, so I will only go over the high level processes here.

**decompose(path='', out='', dataframe=None)**
The decompose() method takes a curatedMetagenomicData (CMD) taxonomic abundance file as input and splits each of the samples up so that each sample has its own taxonomic abundance file. Please specify the path to the CMD file and an output directory for the files to be stored. Optionally, one can also pass in a pandas DataFrame of the CMD file.

**standardPreprocess(directory, keepFiles=True, onlyVirus=False, onlyBacteria=False)**
Takes a directory of decomposed (see above) files as input and creates a pandas DataFrame out of it. Optionally, one can filter for only viruses or bacteria when the DataFrame is being constructed. In addition, the user can also choose to turn keepFiles = False if they want to delete the decomposed file directory after they construct their DataFrame. If they decide to do this, then they must reconstruct the decomposed file directory each time. This is a good way to keep the working directory clean, but it is computationally intensive.  

**binaryData(X, threshold)**
Pass in a features DataFrame and a threshold value. The DataFrame will be iterated through cell by cell and if a given value is less than the threshold value then it will be assigned a "0", if it is above it will be assigned a "1".

**_Machine Learning methods_**

**pca(X, Y, targets=['CRC','control'], colors=['r','b'])**
Performs principal component analysis and plots the principal components. Targets and colors can be optionally specified.

**pcaHeatmap(pca, x, eigenThreshold)**
Uses singular value decomposition to identify the most influential features on the principal components. The user MUST specify an "eigenthreshold". A heat map depicting the strength of the influences will be generated.

**tsne(X, Y, targets=['CRC','control'], colors=['r','b'])**
Performs TSNE (t-distributed stochastic neighbor embedding). Targets and colors can be optionally specified. Uses the Barnes-Hut approximation  O(n*log(n)) as opposed to an exact method O(n^2).

**scree(self, X)**
Generates a scree plot.

**selectFromModel(model, X_train, Y_train)**
Creates an SFM which as input takes any classifier and its training data. This will output the most influential features in the input model.

**correlationMatrix(self, d, Y_train)**
Generates a correlation matrix. This is useful for seeing relationships between features. Feature selection is automatically performed on the input data.

**randomForest(X_train, X_test, Y_train, Y_test, multi_class=False)**
Trains and predicts using a random forest classifier. If the prediction is multi-class the user can set the optional parameter "multi_class = True". This method will return an accuracy score, a confusion matrix, an AUROC score, and a classification report with precision, recall, and other useful information.

**logisticRegression(self, X_train, X_test, Y_train, Y_test, multi_class=False)**
Trains and predicts using a logistic regression classifier (lambda = 0.1). If the prediction is multi-class the user can set the optional parameter "multi_class = True". This method will return an accuracy score, a confusion matrix, an AUROC score, and a classification report with precision, recall, and other useful information.
