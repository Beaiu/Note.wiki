# Python
## cross-validation
### KFold
验证数据取自训练数据，但不参与训练，这样可以相对客观的评估模型对于训练集之外数据的匹配程度。模型在验证数据中的评估常用的是交叉验证，又称循环验证。它将原始数据分成K组(K-Fold)，将每个子集数据分别做一次验证集，其余的K-1组子集数据作为训练集，这样会得到K个模型。这K个模型分别在验证集中评估结果，最后的误差MSE(Mean Squared Error)加和平均就得到交叉验证误差。交叉验证有效利用了有限的数据，并且评估结果能够尽可能接近模型在测试集上的表现，可以做为模型优化的指标使用。  
* option
  * n_split : データをいくつに分けるかを指定するもの。defaultは3。なお、検定はここで指定した数値の数だけ繰り返される。
  * shuffle : defaultはFalseだが、これをTrueにすることで、連続する数字の単純なグループ分けではなく、データセットの中からランダムに値を持ってきてグループを作ることができる。
  * random_state : 乱数制御のパラメータでこれを数値にすることで、毎回同じデータセットが得られる。
### cross_validate
Evaluate metric(s) by cross-validation and also record fit/score times.  
[cross_validate](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_validate.html)

**↓↓↓SAMPLE CODE↓↓↓**
>from sklearn.datasets import load_boston  
>from sklearn.linear_model import LinearRegression  
>from sklearn.model_selection import KFold  
>import pandas as pd  
>
>boston = load_boston()  
>env_data = pd.DataFrame(boston.data, columns = boston.feature_names)  
>price_data = boston.target  
>lr = LinearRegression()  
>kf = KFold(n_splits = 5, shuffle = True, random_state = 1)  
>scores = cross_validate(lr, env_data, price_data, cv = kf, scoring = {"neg_mean_squared_error", "neg_mean_absolute_error"})  
>print(scores)  

