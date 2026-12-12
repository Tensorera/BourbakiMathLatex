## 题面

设 X 是一个局部紧空间，一个局部紧群 G 在其中连续地从左边作用。设 E 是 $\mathcal{M}(X)$ 的一个线性子空间，在诸 $\boldsymbol{\gamma}(s)$ （ $s \in G$ ）下稳定，赋有一个比 $\mathcal{K}(X)$ 中紧收敛拓扑更细的拟完备局部凸拓扑。对每个 $s \in G$ ，设 $\boldsymbol{\gamma}_{\mathrm{E}}(s)$ 为 $\boldsymbol{\gamma}(s)$ 在 E 上的限制。假设 $\mu \in E$ 蕴含 $|\mu| \in E$ ，且 G 在 E 中的表示 $\gamma_{E}$ 是等度连续的。那么，若 $\mu \in \mathbf{E}$ 且 $\nu \in \mathcal{M}^1 (\mathbf{G})$ ，则 $\nu$ 与 $\mu$ 可卷积，并且 $\nu * \mu = \gamma_{\mathbf{E}}(\nu)\mu \in \mathbf{E}$ 。（特别利用 Ch. VI, §1, No. 7 的 Prop. 17。）

## 解答

这里 $E$ 的拓扑细于 $\mathcal M(X)$ 在 $\mathcal K(X)$ 中紧子集上一致收敛的拓扑。按本章定义，等度连续表示包含作用连续及 $\{\gamma_E(s):s\in G\}$ 等度连续这两项条件。因此由 VI §1 命题 17，$\int\gamma_E(s)\mu\,d\nu(s)$ 是 $E$ 中的积分。还须检查作用映射 $(s,x)\mapsto sx$ 的可积性。取 $0\le f\in\mathcal K(X)$，由于 $|\mu|\in E$ 且评价 $\lambda\mapsto\lambda(f)$ 连续，
$$
\sup_{s\in G}\int f(sx)\,d|\mu|(x)
=\sup_{s\in G}(\gamma_E(s)|\mu|)(f)<\infty .
$$
故再对有限的 $|\nu|$ 积分，得 $f(sx)$ 关于变差乘积测度可积，给出可卷积性。应用同一评价泛函于 $E$ 中的积分并用 Fubini，即得 $\nu*\mu=\gamma_E(\nu)\mu$。

---
