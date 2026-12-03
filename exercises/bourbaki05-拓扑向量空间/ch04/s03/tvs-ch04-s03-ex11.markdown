## 题面

设 $(c_{mn})$ 是由 > 0 的数组成的一个二重序列，满足 $c_{m,n} \leqslant c_{m+1,n}$ ，并设 E 是由所有实数序列 $x = (x_n)$ 组成的空间，这些序列使得 $p_m(x) = \sum_n c_{mn} |x_n| < +\infty$ ，对

每个整数 $m$ 成立。我们给 $E$ 赋予由诸半范数 $p_m$ 定义的拓扑，则对于该拓扑 $E$ 是一个满足第一可数公理的 Fréchet 空间；对偶 $E'$ （$E$ 的对偶）可以与由所有满足如下条件的序列 $x' = (x_n')$ 组成的空间等同：$\sup_{n} c_{mn}^{-1} |x_n'| < +\infty$ 至少对

一个 $m$ 成立，且典范双线性型 $\langle x, x' \rangle$ 等同于 $\sum_{n} x_n x_n'$ (IV, 第 47 页,

exerc. 1, c))。假设不存在任何子序列 $(n_k)$ ，使得有一个序列 $(a_m)$ （由 $\geqslant 0$ 的数组成）以及一个指标 $m_0$ ，满足 $c_{m,n_k} \leqslant a_m c_{m_0,n_k}$ 对所有 $m \geqslant m_0$ 以及所有 $k$ 。在这些条件下，$\mathbf{E}'$ 中每个弱收敛序列都强收敛，从而 (IV, 第 60 页, exerc. 10) E 是一个 Montel 空间。（用反证法；若有必要，作一个形如 $(x_n) \mapsto (a_n x_n)$ 的变换，化归为 $c_{m_0 n} = 1$ 对所有 $n$ 及某个 $m_0$ 成立的情形，且存在一个序列 $(x'^{(p)})_{p \geqslant 0}$ 在 $\mathbf{E}'$ 中弱收敛于 0，并满足 $|x_n'^{(p)}| \leqslant 1$ 对每一对 $(p, n)$ ，同时存在 E 中一个有界集 B，由 $p_m(x) \leqslant b_m$ （对所有 $m \geqslant 0$ ）定义，且使得 $\sup_{x \in \mathbf{B}} |\langle x, x'^{(p)} \rangle| \geqslant 2\delta > 0$ 对

每个整数 $p$ 成立。在这些假设下，证明存在整数的一个严格递增序列 $(r_q)$ ，以及点的一个序列 $(x^{(q)})$ （$\mathbf{B}$ 的点），使得

$$
\sum_ {k = r _ {q} + 1} ^ {r _ {q+1}} \left| x _ {k} ^ {(q)} \right| > \delta
$$

对每个指标 $q$ 成立。然后（用反证法）证明：对每个 $q$ ，至少存在一个指标 $s_q$ 使得 $r_q < s_q \leqslant r_{q+1}$ ，并且对每个整数 $m$ 有 $c_{m,s_q} \leqslant b_m 2^{m+2}/\delta$ ，这与假设矛盾。）

## 解答

---
