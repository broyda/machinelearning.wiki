## Format display to be in tabular format

```python
y_pred = regressor.predict(X_test)
np.set_printoptions(precision=2)
print(np.concatenate((y_pred.reshape(len(y_pred),1), y_test.reshape(len(y_test),1)),1))
```
## Making a single prediction
```python
print(regressor.predict([[1, 0, 0, 160000, 130000, 300000]]))
```

## Get the coefficients and slope of the equation

```python
print(regressor.coef_)
print(regressor.intercept_)
```

## Show unique values for a specific column
```python
list(df.BattingTeam.unique())

# No of unique values in this specific column
df.BattingTeam.nunique()

# Unique value and specific counts of that unique value
df.BattingTeam.value_counts()
```

<pre>
Mumbai Indians                 27826
Royal Challengers Bangalore    26512
Kolkata Knight Riders          26192
Chennai Super Kings            25128
Rajasthan Royals               22777
Sunrisers Hyderabad            18196
Delhi Capitals                  7587
Punjab Kings                    3388
Gujarat Titans                  1971
Lucknow Super Giants            1840
</pre>

##  Show **sorted** unique values
```python
x = df.BattingTeam.unique()
x.sort()
x
```

## Length of a dataframe
```python
len(df)
```
## List columns of a dataframe

```python
df.columns
```

## Rearrange columns so as to make it presentable

```python
mergedDF = mergedDF[['ID', 'Season', 'Venue', 'Team1', 'Team2', 'BattingTeam', 'innings', 'overs', 'ballnumber', 'batter', 'bowler', 'total_run']]
```

## Get CPU information
```
!cat /proc/cpuinfo
!cat /proc/meminfo
```