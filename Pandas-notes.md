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
df.describe()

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

## 
```

```