## 题面

**第 4 题**

设 A 为 Noether 环，M 为有限生成 A-模。对每个 $\mathfrak{p} \in \operatorname{Spec}(A)$，令 $\boldsymbol{\mu}^{i}(\mathfrak{p}, M) = \dim_{\kappa(\mathfrak{p})} \operatorname{Ext}_{A_{\mathfrak{p}}}^{i}(\kappa(\mathfrak{p}), M_{\mathfrak{p}})$；用 $(I(\mathfrak{p}), e_{\mathfrak{p}})$ 表示 A-模 $A/\mathfrak{p}$ 的一个内射包。设 I 为 M 的一个极小内射分解（即 $I^{n}$ 都是 $Z^{n}(I)$ 的内射包对每个 $n \geqslant 0$ 成立，参见 A, X, 第 182 页, 习题 13）。证明 A-模 $I^{p}$ 同构于 $\bigoplus_{\mathfrak{p}} I(\mathfrak{p})^{\mu^{p}(\mathfrak{p}, M)}$。

## 解答

Noether 环的每个内射模分解成各 $I(\mathfrak q)$ 的直和，需确定每种重数。局部化于 $\mathfrak p$ 保持内射性，也保持内射分解的极小性。后一事实可由本性扩张的局部化说明：任一非零局部循环子模来自原来的有限循环子模；原本性子模与该循环子模的交在其中本性，故含有其每个相伴素点对应的简单局部层，局部化后仍有非零交。

现在对极小分解 $I_\mathfrak p$ 用 $\operatorname{Hom}_{A_\mathfrak p}(\kappa(\mathfrak p),-)$。所有微分在 socle 上为零，因为循环核本性，包含每条简单子模。因此第 $i$ 项的 socle 维数即 $\mu^i(\mathfrak p,M)$。每个局部化后 $I(\mathfrak q)$ 的分量仅在 $\mathfrak q=\mathfrak p$ 时贡献 $\kappa(\mathfrak p)$ 的一份：其相伴素点局部化后仍只有原来的 $\mathfrak q$，相等时得到剩余域的内射包。故该维数正是 $I(\mathfrak p)$ 的重数，逐点给分解。

---
