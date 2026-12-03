## 题面

对每个多项式 $\mathbf{Q}$ （具有实系数且满足 $\mathrm{Q}(0) = \mathrm{Q}(1)$ 的），用 $\tilde{\mathbf{Q}}$ 表示 $\mathbf{R}$ 上满足下列条件的连续函数：$\tilde{\mathbf{Q}}(x) = \mathbf{Q}(x)$ （对 $0 \leqslant x \leqslant 1$ ），且 $\tilde{\mathbf{Q}}(x + 1) = \tilde{\mathbf{Q}}(x)$ （对每个 $x \in \mathbf{R}$ ）。

a) 对每个整数 $m \geqslant 2$ ，伯努利多项式 $B_{m}$ 是唯一的实系数多项式 Q ：次数为 m 、首项系数为 1 ，满足 $\int_{0}^{1} Q(x) dx = 0$ 、$Q(1) = Q(0)$ ，且使函数 $\tilde{Q}$ 在 R 上 m - 2 次可导并有连续的 $(m - 2)^{nd}$ 阶导数。（对 m 作递归论证。）

b) 证明：对 $m \geqslant 1$ ，

$$
\int_ {0} ^ {1} \mathrm{B} _ {m} (x) e ^ {- 2 \pi i n x} d x = \left\{ \begin{array}{c c c} 0 & \text {if} & n = 0 \\ - \frac {m !}{(2 \pi i n) ^ {m}} & \text {if} & n \neq 0 \end{array} \right. \text {on} \mathbf {Z}.
$$

\* c) 由 b) 推出：对 $0 \leqslant x \leqslant 1$ 和 $m \geqslant 2$ ，有

$$
\mathrm{B} _ {m} (x) = - \frac {m !}{(2 \pi i) ^ {m}} \sum_ {n \in \mathbf {Z} - \{0 \}} \frac {e ^ {2 \pi i n x}}{n ^ {m}}
$$

级数正规收敛。*

## 解答

---
