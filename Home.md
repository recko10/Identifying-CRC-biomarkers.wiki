**Documentation**

Preprocessing:

The preprocessing methods are thoroughly commented in the code, so I will only review the high level processes here.

**decompose()**
The decompose() method takes a curatedMetagenomicData (CMD) taxonomic abundance file as input and splits each of the samples up so that each sample has its own taxonomic abundance file. Please specify the path to the CMD file and an output directory for the files to be stored. Optionally, one can also pass in a pandas DataFrame of the CMD file.

**standardPreprocess()**
Takes a directory of decomposed (see above) files as input and creates a pandas DataFrame out of it. Optionally, one can filter for only viruses or bacteria when the DataFrame is being constructed. In addition, the user can also choose to turn keepFiles = False if they want to delete the decomposed file directory after they construct their DataFrame. If they decide to do this, then they must reconstruct the decomposed file directory each time. This is a good way to keep the working directory clean, but it is computationally intensive.  

**binaryData()**
Pass in a features DataFrame and a threshold value. The DataFrame will be iterated through cell by cell and if a given value is less than the threshold value then it will be assigned a "0", if it is above it will be assigned a "1".