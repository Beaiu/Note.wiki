# Basic Data Exploration
## Pandas
### General functions
https://pandas.pydata.org/docs/reference/api/pandas.get_dummies.html
* **`pandas.get_dummies`**
  * Convert categorical variable into dummy/indicator variables

### DataFrame
https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html
* **`pandas.DataFrame.dropna(axis=0, how='any', thresh=None, subset=None, inplace=False)`**
  * remove missing values

***

# Machine Learning Model
## Sklearn
scikit-learn is easily the most popular library for modeling the types of data typically stored in DataFrames.

user_guide
https://scikit-learn.org/stable/user_guide.html

API
https://scikit-learn.org/stable/modules/classes.html

* split data into training and validation data, for both features and targets
```python
  from sklearn.model_selection import train_test_split
  train_X, val_X, train_y, val_y = train_test_split(X, y, random_state = 0)
```

* Model
  * DecisionTreeRegressor(max_leaf_nodes = max_leaf_nodes, random_state=0)
  * RandomForestRegressor(random_state=1)

***

# Model Validation
## Sklearn
* MAE (Mean Absolute Error)
  * mean_absolute_error(y, predicted_values)
```python
  # compare MAE with differing values of max_leaf_nodes
  from sklearn.metrics import mean_absolute_error
  from sklearn.tree import DecisionTreeRegressor

  def get_mae(max_leaf_nodes, train_X, val_X, train_y, val_y):
    model = DecisionTreeRegressor(max_leaf_nodes = max_leaf_nodes, random_state=0)
    model.fit(train_X, train_y)
    preds_val = model.predict(val_X)
    mae = mean_absolute_error(val_y,preds_val)
    return(mae)
  ……
  for max_leaf_nodes in [5, 50, 500, 5000]:
    my_mae = get_mae(max_leaf_nodes, train_X, val_X, train_y, val_y)
    print("Max leaf nodes: %d  \t\t Mean Absolute Error: %d" %(max_leaf_nodes, my_mae))
```

***
# AutoML (Automated machine learning)
Paid service. Automate the machine learning process.

# Visualization
### matplotlib
https://matplotlib.org/stable/index.html
* pyplot: matplotlibパッケージ内のモジュールを指す。欲しいプロットを作るために暗黙的かつ自動的に図形や軸を作成するインターフェース。基本的にはこのモジュール越しにmatplotlibの機能を活用する。以下のようにインポートして置くのが一般的。`import matplotlib.pyplot as plt`
  * plt.subplots (https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html)

### seaborn
https://seaborn.pydata.org/
* seaborn.distplot:ヒストグラムを描く(kde は kernel density estimation(カーネル密度推定)で、表示したかったらTrue, 表示したくないならFalseを指定します。binsはx軸の刻み目の指定です。)
  * `sns.distplot(train['Age'], kde=False, bins=8, color='blue')`

### plotly
https://plotly.com/python/plotly-express/
