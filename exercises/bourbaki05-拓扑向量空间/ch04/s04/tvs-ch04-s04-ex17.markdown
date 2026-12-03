## 题面

设 E、F 是两个 Banach 空间，u 是从 E 到 F 上的一个严格态射。则存在
一个数 $m > 0$ ，使得对每个 $\varepsilon \in ]0, m[$ 以及每一点 $y \in F$ ，存在 $z \in E$ ，使
得 $u(z) = y$ 且 $\| z \| \leqslant (m - \varepsilon)^{-1} \| y \|$。
**a)** 设 $\mathbf{B}$ 是 E 中的一个闭球 $\| x - a \| \leqslant r$ ，并设 w 是从 $\mathbf{B}$ 到 F 中的一个映射，满足
下列条件：$1^{\circ}\ \sup_{x \in \mathbf{B}} \| w(x) \| = M < +\infty; 2^{\circ}$ 存在一个数 $k > 0$ ，
使得对所有 $x, x'$ （属于 $\mathbf{B}$ ），有 $\| w(x) - w(x') \| \leqslant k \| x - x' \|$ （“Lipschitz 条件”）。证明：若 $k < m$ 且 $M < r(m - k)$ ，则 $\mathbf{B}$ 在映射 $x \mapsto u(x) + w(x)$
下的像包含一个以 $b = u(a)$ 为中心的球。（证明：对每个 $y \in F$ （足够接近于 $b$ 的），可以定义
一个序列 $(x_n)_{n \geqslant 0}$ （$\mathbf{B}$ 的点的），使得 $u(x_0) = y$ 且 $u(x_n) = y - w(x_{n-1})$ （对 $n \geqslant 1$ ），
并且使得 $(x_n)$ 收敛于 $\mathbf{B}$ 的一点。）

**b)** 假设 $w$ 是从整个 $E$ 到 $F$ 中的一个映射，使得 $\| w(x) - w(x') \| \leqslant k \| x - x' \|$ 对所有 $x, x'$ （属于 $E$ ）成立。证明：若 $k < m$ ，则 $u + w$ 是从 $E$ 到 $F$ 上的一个满射且开的映射。c) 特别地，若 $w$ 是从 $E$ 到 $F$ 中的一个连续线性映射且 $\| w \| < m$ ，则 $v = u + w$ 是从 $E$ 到 $F$ 上的一个严格态射。若 $\varepsilon \in ]0, m[$ ，则对每个 $x \in v^{-1}(0)$ （满足 $\| x \| = 1$ ），存在 $x_0 \in u^{-1}(0)$ 使得 $\| x - x_0 \| \leqslant \| w \| / (m - \varepsilon)$ ；若此外 $\| w \| < m - \varepsilon$ ，则对每个 $x_0 \in u^{-1}(0)$ （满足 $\| x_0 \| = 1$ ），存在 $x \in v^{-1}(0)$ 使得

$$
\left\| x - x _ {0} \right\| \leqslant \| w \| / (m - \varepsilon - \| w \|).
$$

由此推出：若存在 E 的一个闭向量子空间 G，它是 $u^{-1}(0)$ 的补，则 G 也是 $v^{-1}(0)$ 的补，只要 $\|w\|$ 足够小（用反证法：证明 $v^{-1}(0)$ 到 $u^{-1}(0)$ 上的投影不能包含于 $u^{-1}(0)$ 的一个闭超平面中；另一方面，注意存在 a > 0，使得每个点 $x \in G$ （满足 $\|x\| = 1$ ）都有 $\geqslant a$ 的距离到 $u^{-1}(0)$ ）。

## 解答

---
