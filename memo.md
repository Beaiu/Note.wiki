printの使い方
print('col1:',type(col1))
print(col1)
col2 = data['service_type_code'].str.cat(data['service_code'].astype(str), sep='_')
print('col2:',type(col2))
print(col2)
pd.merge(col1,col2.to_frame(),left_index=True, right_index=True)


https://qiita.com/taro-ari/items/9f54536fe3c623813db1
https://note.nkmk.me/python-file-io-open-with/

os.path.exists
Json.load
sys.path.append


scikit-learn に付属しているデータセット
https://pythondatascience.plavox.info/scikit-learn/scikit-learn%E3%81%AB%E4%BB%98%E5%B1%9E%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88

#sys.path.append(os.path.join(os.getcwd(), "../M3Box"))
#sys.path.append(os.getcwd()+"/../M3Box")
sys.path.append("../M3Box")
import M3Box_tools as M3tools
import DBAccess as DB
from _M3Box import M3Box
#import _M3Box as M3Box

scikit-learn
・　train_test_split
scikit-learnでデータを訓練用とテスト用に分割する
https://note.nkmk.me/python-sklearn-train-test-split/
https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html
 # from sklearn.model_selection import train_test_split

・ preprocessing.StandardScaler()
https://helve-python.hatenablog.jp/entry/scikitlearn-scale-conversion
・ 線形回帰
https://qiita.com/0NE_shoT_/items/08376b08783cd554b02e
https://www.javatpoint.com/linear-regression-vs-logistic-regression-in-machine-learning
https://qiita.com/0NE_shoT_/items/b702ab482466df6e5569
https://pythondatascience.plavox.info/scikit-learn/%E5%9B%9E%E5%B8%B0%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E8%A9%95%E4%BE%A1
・ dataset
https://pythondatascience.plavox.info/scikit-learn/scikit-learn%E3%81%AB%E4%BB%98%E5%B1%9E%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88
・ hyperparameter
https://www.codexa.net/hyperparameter-tuning-python/
https://machinelearningmastery.com/hyperparameter-optimization-with-random-search-and-grid-search/

・ Grid Search
https://qiita.com/yhyhyhjp/items/c81f7cea72a44a7bfd3a

・ Others
https://nozma.github.io/ml_with_python_note/index.html
https://note.nkmk.me/python-pandas-query/
https://note.nkmk.me/python-enumerate-start/

・ Pandas
https://qiita.com/tanemaki/items/2ed05e258ef4c9e6caac
https://note.nkmk.me/python-pandas-at-iat-loc-iloc/

・　Numpy
https://deepage.net/features/numpy-argmax.html

