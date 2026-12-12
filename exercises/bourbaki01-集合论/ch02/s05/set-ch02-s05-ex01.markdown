## 题面

让 $(\mathbf{X}_t)_{t \in I}$ 是一个集合族。证明如果 $(\mathbf{Y}_t)_{t \in I}$ 是一个集合族，使得 $\mathbf{Y}_t \subset \mathbf{X}_t$ 对于每一个 $t \in I$ ，那么

$$
\prod_ {i \in I} Y _ {i} = \bigcap_ {i \in I} p r _ {i} ^ {- 1} (Y _ {i}).
$$

## 解答

在公共底集 $\prod_{i\in I}X_i$ 中，一个族 $(x_i)$ 属于 $p_i^{-1}(Y_i)$ 当且仅当其第 $i$ 个坐标在 $Y_i$ 中。故同时属于所有这些逆像，恰等价于属于 $\prod_iY_i$。当 $I$ 为空时，空交取相对于该公共底集，等式两边均为只含空族的单点集。

---
