## 题面

¶ 设 X 是拓扑空间，Y、Z 是两个度量空间，其度量分别为 d、d'。设 f: X × Y → Z 是这样一个映射：对每个 x₀ ∈ X，y → f(x₀, y) 在 Y 上连续；对每个 y₀ ∈ Y，x → f(x, y₀) 在 X 上连续。

a) 对每个实数 $\varepsilon > 0$、每个 $b \in \mathbf{Y}$ 与每个 $x \in \mathbf{X}$，用 $g(x; b, \varepsilon)$ 表示满足下列条件的数 $\alpha > 0$ 的上确界：由关系 $d(b, y) < \alpha$ 可推出 $d'(f(x, b), f(x, y)) \leqslant \varepsilon$。试证函数 $x \to g(x; b, \varepsilon)$ 是上半连续的。

b) 若 X 是贝尔空间，试由 a) 与定理 2 推出：对每个 $b \in Y$，存在 X 中的集 $S_{b}$，其补集是贫集，使得 f 在 $(a, b)$ 处对每个 $a \in S_{b}$ 连续。

## 解答

**a)** 固定 $b\in Y$ 与 $\epsilon>0$。对 $r>0$ 有
\[
\{x:g(x;b,\epsilon)\ge r\}
=\bigcap_{d(b,y)<r}\{x:d'(f(x,b),f(x,y))\le\epsilon\}.
\]
若上确界至少是 $r$，任何 $d(b,y)<r$ 均小于一些合格半径，故成立右边条件；反之半径 $r$ 本身合格。分别连续性给出右边各集闭，故 $g$ 上半连续（容许值 $+\infty$）。它处处正，因为每个 $x$ 的 $y$-截面在 $b$ 连续。

**b)** 对固定 $b$ 及每个 $n\ge1$，闭集 $\{g(\cdot;b,1/n)\ge1/m\}$ 在 $m\ge1$ 时覆盖 $X$。贝尔性质使它们的内部之并 $G_n$ 稠密开（在任一非空开集应用贝尔性质）。令 $S_b=\bigcap_nG_n$，余集贫。若 $a\in S_b$，给定容差 $\epsilon>0$，取 $1/n<\epsilon/2$，则有 $a$ 的开邻域 $U$ 和 $m$，使 $g(x;b,1/n)\ge1/m$ 对 $x\in U$ 成立。缩小 $U$ 使 $d'(f(x,b),f(a,b))<\epsilon/2$，由 $x$-截面连续性可行。于是对 $x\in U$、$d(y,b)<1/m$ 有
\[
d'(f(x,y),f(a,b))
\le d'(f(x,y),f(x,b))+d'(f(x,b),f(a,b))<\epsilon .
\]
所以 $f$ 在 $(a,b)$ 连续。

---
