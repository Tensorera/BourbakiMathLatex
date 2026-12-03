## 题面

在环中，由一个左理想生成的右理想是一个双边理想。

## 解答

设 $\mathfrak a$ 为左理想，由它生成的右理想由所有有限和 $\sum_{i=1}^k a_i r_i$（$a_i\in\mathfrak a$、$r_i\in A$）组成，因为该集合是含 $\mathfrak a=\mathfrak a1$ 的右理想，且每个含 $\mathfrak a$ 的右理想都包含这样的和。再对任意 $s\in A$，有
$$
s\sum_i a_i r_i=\sum_i(sa_i)r_i,
$$
其中 $sa_i\in\mathfrak a$，故它也在左乘下稳定，是双边理想。

---
