## 题面

**a)** 若 u 与 v 为任意两个实数，试对 $1 < p < +\infty$ 证明不等式

$$
| u + v | ^ {p} \leqslant | u | ^ {p} + p v u | u | ^ {p - 2} + a \sum_ {r = 2} ^ {[ p ]} | v | ^ {r} | u | ^ {p - r} + b | v | ^ {p},
$$

其中 $a$ 与 $b$ 是两个仅依赖于 $p$ 的常数，而 $[p]$ 是 $p$ 的整数部分（FRV, III, §2, 习题 6）。

**b)** 设 $(f_n)$ 为在 $\mathbf{L}^p$ 中关于弱化拓扑 $(1 < p < +\infty)$ 收敛于 0 的一个序列。证明存在子序列 $(f_{n_k})$（取自 $(f_n)$），使在令 $s_m = \sum_{k=1}^{m} f_{n_k}$ 时，有

$$
\left| \int s _ {m - 1} | s _ {m - 1} | ^ {p - 2} f _ {n _ {m}} d \mu \right| \leqslant 1
$$

（递归地定义序列 $(n_k)$）。由此，利用 $a$ 与 Hölder 不等式推出：若 $p > 2$，则存在两个常数 $a, b$ 使

$$
\mathrm{N} _ {1} (| s _ {n} | ^ {p}) \leqslant \mathrm{N} _ {1} (| s _ {n - 1} | ^ {p}) + a + b \mathrm{N} _ {1} (| s _ {n - 1} | ^ {p - 2}),
$$

而若 $1 < p \leqslant 2$，则存在一个常数 $c$ 使

$$
\mathrm{N} _ {1} \big (| s _ {n} | ^ {p} \big) \leqslant \mathrm{N} _ {1} \big (| s _ {n - 1} | ^ {p} \big) + c.
$$

由此得出结论：

$$
\begin{array}{l l} \mathrm{N} _ {p} (s _ {n}) = O (n ^ {1 / 2}) & \text { for } p > 2 \\ \mathrm{N} _ {p} (s _ {n}) = O (n ^ {1 / p}) & \text { for } 1 <   p \leqslant 2. \end{array}
$$

**c)** 证明前面的结果一般不能改进（参见习题 19 与 20 b)）。

## 解答

---
