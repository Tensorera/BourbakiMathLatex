## 题面

设 A 是环，m 是 A 的一个极大左理想。设 B 是 A 中使 $mb \subset m$ 的元素 b 组成的集合。证明 B 是 A 的包含 m 的、且 m 在其中是双边理想的最大子环。设 S 是 A-模 $A_{s}/m$，D 是它的交换子，$\pi$ 是从 $A_{s}$ 到 S 的典范映射。证明：给定 $b \in B$，存在唯一元素 $u_{b}$ 属于 $\operatorname{End}_{\mathrm{A}}(\mathrm{S})$，使 $u_{b}(\pi(a)) = \pi(ab)$ 对每个 $a \in A$ 成立。映射 $b \mapsto u_{b}$ 诱导出从 B/m 到 $\operatorname{End}_{\mathrm{A}}(\mathrm{S})$ 的一个同构。

## 解答

由 $\mathfrak m$ 是左理想，$\mathfrak m$ 的元素自身都在 $B$ 中。$B$ 含 $1$，且对加法、取负和乘法封闭，后一条由 $\mathfrak m bb'\subset\mathfrak m b'\subset\mathfrak m$ 得到。$\mathfrak m$ 在 $B$ 中是双边理想，而任何具有题中性质的子环的元素按定义都在 $B$ 中。因此 $B$ 最大。

对 $b\in B$，$a+\mathfrak m\mapsto ab+\mathfrak m$ 良定义且左 $A$-线性。反过来，每个 $u\in\operatorname{End}_A(S)$ 由 $u(1+\mathfrak m)=b+\mathfrak m$ 决定；由于 $\mathfrak m$ 零化 $1+\mathfrak m$，它也零化其像，故 $\mathfrak m b\subset\mathfrak m$。映射的核恰为 $\mathfrak m$。按通常复合顺序，$u_b\circ u_c=u_{cb}$，故所得是 $(B/\mathfrak m)^{\mathrm{op}}\simeq\operatorname{End}_A(S)$。题面若使用相反的自同态乘法约定，则可省写反环。

---
