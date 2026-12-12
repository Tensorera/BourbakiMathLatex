## 题面

设 X、Y、Z 是三个度量空间，H 是 $\mathcal{C}(X \times Y; Z)$ 的一个子集。假设对每个 $x_{0} \in X$ ，当 u 跑遍 H 时映射 $u(x_{0}, .)$ 所成之集是 $\mathcal{C}(Y; Z)$ 的一个等度连续子集，且对每个 $y_{0} \in Y$ ，映射 $u(., y_{0})$ 所成之集当 u 跑遍

H 时是 $\mathcal{C}$ (X; Z) 的一个等度连续子集。证明若 X 是完备的，则对每个 $b \in \mathbf{Y}$ ，存在 X 中的一个集 $S_b$ ，它的余集在 X 中是贫集，且对每个 $a \in \mathbf{S}_b$ ，集 H 在 $(a, b)$ 处等度连续。（应用第 IX 章，§ 5，习题 23，并利用第 X 章，§ 2，命题 1，推论 1。）

## 解答

固定 \(b\in Y\)。对每个整数 \(k,m\ge1\)，令
\[
 E_{km}=\{x\in X:d(u(x,y),u(x,b))\le 1/k
          \text{ 对所有 }u\in H,\ d_Y(y,b)<1/m\}.
\]
各集合闭，因为对每个固定的 \(u,y\) 有一个连续函数所给的闭条件。由固定 \(x\) 时的等度连续性，\(\bigcup_m E_{km}=X\) 对每个 \(k\) 成立。完备度量空间是 Baire 空间，故 \(\bigcup_m\operatorname{int}E_{km}\) 开且稠密。令 \(S_b\) 为这些开集关于 \(k\) 的交，其补集第一纲。

给定 \(a\in S_b,\epsilon>0\)，取 \(k\) 使 \(1/k<\epsilon/2\)，再取 \(m\) 和 \(a\) 的邻域 \(U\subset E_{km}\)。由截面 \(u(\cdot,b)\) 这一族在 \(a\) 等度连续，缩小 \(U\) 使所有 \(u\) 都满足 \(d(u(x,b),u(a,b))<\epsilon/2\) 于 \(U\)。于是对 \(x\in U,d_Y(y,b)<1/m\)，
\[
 d(u(x,y),u(a,b))\le d(u(x,y),u(x,b))+d(u(x,b),u(a,b))<\epsilon.
\]
这给出 \((a,b)\) 处的等度连续性。

---
