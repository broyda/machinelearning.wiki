# Handling missing values  
Say, we replace the missing value of age with the median age everywhere in the dataset. We also create an extra feature which we set to 1 if age is missing, 0 otherwise. The advantage of this approach is that we attach some importance (via the 1 flag) to those records which has missing age.  



# Standard scalar vs min max scalar  
Use standard scalar if the data follows Normal distributions, it tends to work well with most ML algorithms.  
For some deep learning techniques like image scaling (divide by 255), use min max scalar.  

# Categorical Encoding
For nominal -> one hot encoding  
For ordinal -> ordinal encoding  (developer need to specify the order)  
For labels (categorical labels) -> Label encoding  

The very first task is to identify which **type** of categorical variable the features are.  

# Robust scalar  

# Gaussian transformation
For skewed distribution, we try to convert to Gaussian distribution by applying certain transformation such as logarithmi, inverse etc.  
Some machine learning algorithms like linear and logistic assume that the features are normally distributed. Improves accuracy and performance  

# How do we check whether feature is guassian or normal distributed?
Use Q-Q plot