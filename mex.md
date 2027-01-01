# Mex (Minimum Excluded Value)

補集合の最小値.  
明記されない場合,全体集合は $\mathbb{Z}_{\ge0}$ とする.

## 例

$ \mathrm{mex}(\empty) = 0 $  
$ \mathrm{mex}(\{1,2,3\}) = 0 $  
$ \mathrm{mex}(\{0,2,4,6,...\}) = 1 $
$ \mathrm{mex}(\{0,1,4,7,12\}) = 2 $

## 実装

補集合を持っておく.  
 $\mathrm{mex}$ は集合の要素数を超えないため,要素数の最大を $N$ として $[0,N)$ の値を持っておけばOK.

- addクエリ: 補集合から値を削除
- removeクエリ: 補集合に値を追加
- mexクエリ: 補集合の最小値を返す

多重集合の場合は要素数を持っておく.  
PriorityQueueを使ってaddクエリはmexクエリのときに遅延評価すれば高速化できる.
