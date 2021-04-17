# Pandas

***

https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.head.html


* **`pandas.Dataframe.head(n=5)`**
  * Return the first n rows. Default n is 5.
  * For negative values of n, this function returns all rows except the last n rows, equivalent to `df[:-n]`
* **`pandas.Dataframe.tail(n=5)`**
  * Return the last n rows. Default n is 5.
  * For negative values of n, this function returns all rows except the first n rows, equivalent to `df[n:]`
* **`pandas.Dataframe.loc`**
  * Access a group of rows and columns by label(s) or a boolean array.