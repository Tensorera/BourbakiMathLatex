## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

若 $\lambda \in \mathrm{P}_{++}$，以 $\rho_{\lambda}:\mathrm{U}(\mathfrak{g})\to \mathrm{End}(\mathrm{E}(\lambda))$ 表示由单模 $\mathrm{E}(\lambda)$ 定义的表示。我们有 $\mathrm{Im}(\rho_{\lambda}) = \mathrm{End}(\mathrm{E}(\lambda));$ 置 $\mathfrak{m}_{\lambda} = \mathrm{Ker}(\rho_{\lambda})$。$a)$ 证明 $\mathfrak{m}_{\lambda}$ 两两不同，并且它们正是这样的所有双边理想：$\mathfrak{m}$ 属于 $\mathrm{U}(\mathfrak{g})$，且 $\mathrm{U}(\mathfrak{g}) / \mathfrak{m}$ 为有限维单 $k$-代数。

**b)** 若 I 是 $P_{++}$ 的有限子集，置 $m_{I} = \bigcap_{\lambda \in I} m_{\lambda}$。证明典则映射 $U(\mathfrak{g}) / \mathfrak{m}_{I} \to \prod_{\lambda \in I} U(\mathfrak{g}) / \mathfrak{m}_{\lambda}$ 是同构，并且 $U(\mathfrak{g})$ 的每个有限余维双边理想恰好等于某个 $m_{I}$。

**c)** 证明 $\mathrm{U}(\mathfrak{g})$ 的主反自同构将 $\mathfrak{m}_{\lambda}$ 变为 $\mathfrak{m}_{\lambda^*}$，其中 $\lambda^{*} = -w_{0}\lambda$（参见~命题11）。

## 解答

**a)** 由绝对单性和密度定理，像为 $\operatorname{End}_k(E(\lambda))$。若两个核相同，同一矩阵代数的唯一单模给出两个最高权相同。若 $U/\mathfrak m$ 是有限维单代数，取其单模；这个有限维 $\mathfrak g$-模仍单，故为某 $E(\lambda)$，其零化子为 $\mathfrak m$。

**b)** 互异的极大双边理想两两余素，有限中国剩余定理适用。任意有限余维双边理想的商作为左 $\mathfrak g$-模完全可约。其左正则模的零化子为零，因此原理想是商中出现的有限多个单模零化子的交。由矩阵直积分解知该有限集合唯一。

**c)** 主反自同构 $S$ 满足 $S(x)=-x$，故使对偶作用为 $\rho_\lambda(S(u))$ 的转置。对偶最高权为 $-w_0\lambda$，从而 $S(\mathfrak m_\lambda)=\mathfrak m_{\lambda^*}$。

---
