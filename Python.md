# Python
## 教師あり学習

## スケール変換（データ前処理）
スケール変換は、扱う数値データを何らかの規則で変換するものである。機械学習で桁数の異なるデータをまとめて扱うときには、スケール変換がほぼ必須となる。  
https://helve-python.hatenablog.jp/entry/scikitlearn-scale-conversion
* StandardScaler: 標準化（平均0, 分散1）
* RobustScaler: 外れ値に頑健な標準化
* MinMaxScaler: 正規化（最大1, 最小0）


## cross-validation
**↓↓↓SAMPLE CODE↓↓↓**
```python
from sklearn.datasets import load_boston  
from sklearn.linear_model import LinearRegression  
from sklearn.model_selection import KFold  
import pandas as pd  

boston = load_boston()  
env_data = pd.DataFrame(boston.data, columns = boston.feature_names)  
price_data = boston.target  

#線形回帰モデルの呼び出し 
lr = LinearRegression()     

# cross_val_score
# 对数据集进行指定次数的交叉验证并为每次验证效果评测
result = cross_val_score(lr, env_data, price_data, cv = 10)
print(result)

# KFold
# 验证数据取自训练数据，但不参与训练，这样可以相对客观的评估模型对于训练集之外数据的匹配程度。模型在验证数据中的评估常用的是交叉验证，又称循环验证。它将原始数据分成K组(K-Fold)，将每个子集数据分别做一次验证集，其余的K-1组子集数据作为训练集，这样会得到K个模型。这K个模型分别在验证集中评估结果，最后的误差MSE(Mean Squared Error)加和平均就得到交叉验证误差。交叉验证有效利用了有限的数据，并且评估结果能够尽可能接近模型在测试集上的表现，可以做为模型优化的指标使用。  
# (option) n_split : データをいくつに分けるかを指定するもの。defaultは3。なお、検定はここで指定した数値の数だけ繰り返される。
# (option) shuffle : defaultはFalseだが、これをTrueにすることで、連続する数字の単純なグループ分けではなく、データセットの中からランダムに値を持ってきてグループを作ることができる。
# (option) random_state : 乱数制御のパラメータでこれを数値にすることで、毎回同じデータセットが得られる。
kf = KFold(n_splits = 5, shuffle = True, random_state = 1)  

# cross_validate
# Evaluate metric(s) by cross-validation and also record fit/score times.  
# https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_validate.html
# ------parameter------
# estimator (lr) : the object to use to fit the data
# X (env_data) : the data to fit
# y (price_data) : the target variable to try to predict in the case of supervised learning
# cv : determines the cross-validation splitting strategy
# scoring : a single str or a callable to evaluate the predictions on the test set (https://scikit-learn.org/stable/modules/model_evaluation.html#scoring-parameter)
# ------return------
# test_score : The score array for test scores on each cv split
# fit_time : The time for fitting the estimator on the train set for each cv split
# score_time : The time for scoring the estimator on the test set for each cv split
scores = cross_validate(lr, env_data, price_data, cv = kf, scoring = {"neg_mean_squared_error", "neg_mean_absolute_error"})  
print(scores)  

```
