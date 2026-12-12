## 题面

设 $(\mathbf{G}_t)_{t \in \mathbf{I}}$ 是拓扑空间 $\mathbf{X}$ 上一些等价关系的图象（《集合论》，第二章，§ 6，第 1 目）组成的族，且设 $\mathbf{R}_t$ 是关系 $(x, y) \in \mathbf{G}_t$；则

$$
\mathbf {G} = \bigcap_ {\iota \in \mathbf {I}} \mathbf {G} _ {\iota}
$$

是 X 上一个等价关系 R 的图象。证明存在商空间 X/R 到积空间 $\prod_{i}\left(X/R_{i}\right)$ 中的一个典范连续单射。

## 解答

等价关系的交仍自反、对称且传递。令 $q_i:X\to X/R_i$ 为商映射，则 $(q_i)_i$ 连续，其相等关系恰为 $R$。于是它沿 $q:X\to X/R$ 降为连续映射，而且由该相等关系的刻画可知降下来的映射单射。

---
