## 题面

**第 18 题**

**(a)** 设 $\mathbf{A}$ 是环，$\mathbf{M}$ 是 $\mathbf{A}$ -模。证明：若 $\mathfrak{p}$ 是 $\operatorname{Ass}_f(\mathbf{M})$ 的极小元，则 $\{0\}$ 关于 $\mathfrak{p}$ 在 $\mathbf{M}$ 中的饱和是 $\mathfrak{p}$ -准素的于 $\mathbf{M}$ 之中（参见 § 1，习题 17 (b)）。

**(b)** 设 p 是 A 的素理想。证明对每个整数 n > 0 ，$p^{n}$ 在 A 中关于 p 的饱和在 A 中是 p-准素的（利用习题 14 (a)）；该饱和记作 $p^{(n)}$ ，称为 p 的 n 次符号幂。

**(c)** 证明：若 A 的每个素理想都是极大的，则对每个 A-模 M 及 M 的每个子模 N，N 是 M 中一个准素子模族（有限或无限）的交（利用 (a) 及 § 1 的习题 17 (i)）。

## 解答

**(a)** 由弱伴随素的局部化定理，$M_\mathfrak p$ 的弱伴随素理想只含 $\mathfrak pA_\mathfrak p$，因为 $\mathfrak p$ 在 $\operatorname{Ass}_f(M)$ 中极小。令 $Q=\ker(M\to M_\mathfrak p)$，则 $M/Q$ 是 $M_\mathfrak p$ 的非零 $A$ 子模（某个非零局部分式的分子像也非零）。$\mathfrak p$ 外的元素均在局部化上可逆，而 $\mathfrak p$ 内的元素在那里殆幂零。因此 $Q$ 为 $\mathfrak p$-准素。

**(b)** 在 $A/\mathfrak p^n$ 中，$\mathfrak p$ 是零理想上的极小素，由元素 $1$ 给出，且任何支撑素都包含它。应用 (a)，再拉回 $A$，便得到 $\mathfrak p^{(n)}$ 为 $\mathfrak p$-准素。

**(c)** 对 $M/N$ 应用 §1 第 17 题 (i)，零是各弱伴随素的饱和之交。所有素理想都极大时，每个弱伴随素都为极小成员，故这些饱和由 (a) 皆准素。拉回便给 $N$ 的所述分解，允许一般无限交。

---
