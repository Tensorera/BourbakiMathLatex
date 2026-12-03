## 题面

设 G = R，$\pi$ 为 G 在 $\mathrm{L}^{2}(\mathbf{R})$ 中的正则表示。证明 $\chi \leqslant \pi$ 对每个特征标 $\chi \in \widehat{G}$ 成立。

## 解答

采用左正则 $\pi(g)f(t)=f(t-g)$。对 $R>0$ 取单位向量
$$
f_R(t)=(2R)^{-1/2}1_{[-R,R]}(t)\overline{\chi(t)} .
$$
则由平移区间的重叠长度，
$$
\langle f_R,\pi(g)f_R\rangle
=\chi(g)\,\frac{\max(2R-|g|,0)}{2R}.
$$
当 $R\to\infty$，这在任意紧集上一致趋于 $\chi(g)$，所以 $\chi\le\pi$。

---
