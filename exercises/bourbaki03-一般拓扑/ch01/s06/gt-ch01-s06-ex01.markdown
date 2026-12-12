## 题面

求有限集上所有可能的滤子。

## 解答

有限底集 $X$ 的任何滤子 $\mathfrak F$ 只有有限多成员，故交 $A=\bigcap\mathfrak F$ 属于 $\mathfrak F$ 且非空。由向上封闭，$\mathfrak F=\{M\subset X:A\subset M\}$。反之每个非空 $A$ 给这样的滤子，不同 $A$ 给不同滤子；总数 $2^{|X|}-1$。

---
