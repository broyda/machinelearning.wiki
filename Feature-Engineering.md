# Standard scalar vs min max scalar  
Use standard scalar if the data follows Normal distributions, it tends to work well with most ML algorithms.  
For some deep learning techniques like image scaling (divide by 255), use min max scalar.  

# Robust scalar  

# Gaussian transformation
For skewed distribution, we try to convert to Gaussian distribution by applying certain transformation such as logarithmi, inverse etc.  
Some machine learning algorithms like linear and logistic assume that the features are normally distributed. Improves accuracy and performance  

# How do we check whether feature is guassian or normal distributed?
Use Q-Q plot