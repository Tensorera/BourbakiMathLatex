## 题面

设G为一个群，H为G的一个子群。G的任意子集T，若它与模H的每个左陪集恰好交于一点，则称T为模H的左陪集的一个代表系（参见集合论，II，§6，第2号）；此条件等价于以下条件：

映射 $(x,y)\mapsto xy$ 是 $\mathbf{T}\times \mathbf{H}$ 到 $\mathbf{G}$ 上的一个双射。

(a) 设 $\mathbf{T}$ 是这样的一个代表系；对所有 $g \in \mathbf{G}$ 与所有 $t \in \mathbf{T}$ ，设 $x(g, t) \in \mathbf{T}$ 与 $y(g, t) \in \mathbf{H}$ 满足 $gt = x(g, t)y(g, t)$ 。设 $\mathbf{S}$ 是 $\mathbf{G}$ 的一个生成 $\mathbf{G}$ 的子集。证明元素 $y(g, t), g \in \mathbf{S}, t \in \mathbf{T}$ 生成 $\mathbf{H}$ 。（设 $\mathbf{H}'$ 为 $\mathbf{H}$ 的由这些元素生成的子群，证明 $\mathbf{T}.\mathbf{H}'$ 在诸平移 $\boldsymbol{\gamma}_g, g \in \mathbf{S}$ 下稳定，从而在诸 $\boldsymbol{\gamma}_g, g \in \mathbf{G}$ 下也稳定，并由此推出 $\mathbf{T}.\mathbf{H}' = \mathbf{G}$ ，从而 $\mathbf{H}' = \mathbf{H}$ 。）

(b) 假设 (G:H) 是有限的。证明：G 能被有限子集生成当且仅当 H 能被有限子集生成。

## 解答

**(a)** 乘法映射 $T\times H\to G$ 双射，因为每个 $g$ 的左陪集 $gH$ 唯一确定 $t\in T$，再唯一确定 $h=t^{-1}g$。设 $H'$ 为诸 $y(g,t)$ 生成的子群。对 $g\in S$，
$$
g(th)=x(g,t)\,y(g,t)h\qquad(t\in T,\ h\in H').
$$
左乘 $g$ 置换左陪集，所以 $t\mapsto x(g,t)$ 置换 $T$。而左乘 $y(g,t)$ 将 $H'$ 双射到自身。因此 $g(TH')=TH'$，对 $g^{-1}$ 也成立。由 $S$ 生成 $G$，得 $TH'$ 在所有左平移下不变。它非空，故 $TH'=G$。利用 $T\times H$ 中分解的唯一性可知 $H'=H$。

**(b)** 若 $G$ 有有限生成集 $S$ 且 $[G:H]<\infty$，取有限代表系 $T$，则 (a) 给出的生成元只有有限多个。若 $H$ 有有限生成集 $S_H$，则 $T\cup S_H$ 生成 $G$，因为 $G=TH$。

---
