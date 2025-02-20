## 1. Accessing help
```
? df.help
```

## 2. Print non null count and types of the columns. Also print memory this dataframe is using 
```
df.info()
```

## 2. Print summary statistics such as mean, count, std dev, min, max, IQR for numerical columns. 
```
# Non numerical columns are ignored
df.describe().T # Transpose it for better formatting+

# If you want a different set of IQR percentiles, specify them like so
dataset.describe(percentiles=[0.2, 0.5, 0.8])
```

## 3. Check number of rows and columns
```
df.shape
```

## 4. List all columns
```
df.columns
# Convert into a standard Python list
list(df.columns) 
```
## Show two columns side by side
```
df["age", "height"]
```

## What is the difference between loc and iloc
```
df.loc[4, 'age']  # Here 4 refers to an actual ID value, not necessarily the index which does not have gaps
df.loc[4, ['age', 'height']

# but with iloc need to specify a number instead, 
df.iloc[4, 2]    # Here 4 refers to the 4th row, even though the indexed column may not even have a value of 4 anywhere

# or give me 4th row with first two columns
df.iloc[4, 0:1]
```

## 
```

```