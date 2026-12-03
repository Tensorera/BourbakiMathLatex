## 题面

¶ 我们说实数序列 $(x_{n})$（含于区间 $[0, 1]$）在这个区间中是一致分布的，如果

$$
\lim _ {n \to \infty} \frac {\nu_ {n} (\alpha , \beta)}{n} = \beta - \alpha\tag{1}
$$

对每对数 $\alpha$、$\beta$（满足 $0 \leqslant \alpha \leqslant \beta \leqslant 1$）都成立，其中 $\nu_{n}(\alpha, \beta)$ 表示指标 $i$（满足 $1 \leqslant i \leqslant n$ 且 $\alpha \leqslant x_{i} \leqslant \beta$）的个数。

证明：若序列 $(x_{n})$ 一致分布且 $\mathbf{f}$ 是 $[0, 1]$ 上的规则函数，则

$$
\lim _ {n \rightarrow \infty} \frac {1}{n} \sum_ {i = 1} ^ {n} \mathbf {f} (x _ {i}) = \int_ {0} ^ {1} \mathbf {f} (t) d t\tag{2}
$$

（化为 $\mathbf{f}$ 是阶梯函数的情形）。逆命题。

证明：为使序列 $(x_{n})$ 一致分布，只需关系 (2) 对每个实函数 f（属于赋以一致收敛拓扑的 [0, 1] 上实连续函数空间中的一个稠密集）成立。

## 解答

---
