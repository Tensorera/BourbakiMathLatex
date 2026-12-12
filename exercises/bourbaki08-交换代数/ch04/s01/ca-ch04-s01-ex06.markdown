## 题面

**第 6 题** ¶

设 A 是环，E 是 A-模。

**(a)** 证明：要使 A 的素理想 p 属于 Supp(E)，必须且只需存在 E 的子模 F 使 $p \in \text{Ass}(E/F)$ （要证条件必要，考虑 E 中形如 px 的子模 F，其中 $x \in E$ ；要证条件充分，用第 3 节命题 7）。

**(b)** 假设 A 是 Noether 环且 E 有限生成。证明对每个素理想 $\mathfrak{p}\in\operatorname{Supp}(\mathrm{E})$ ，存在 E 的合成列 $(\mathrm{E}_{i})_{0\leqslant i\leqslant n}$ ，使得对 $0\leqslant i\leqslant n-1$ ，$E_{i}/E_{i+1}$ 同构于 $A/p_{i}$ ，其中 $p_{i}$ 是素理想，且诸 $p_{i}$ 中有一个等于 p。

## 解答

**(a)** 若 $E_\mathfrak p\ne0$，选 $x$ 使 $x/1\ne0$，故 $\operatorname{Ann}(x)\subseteq\mathfrak p$。置 $F=\mathfrak p x$。$ax\in F$ 等价于 $ax=bx$ 对某个 $b\in\mathfrak p$，从而等价于 $a\in\mathfrak p$。所以 $x+F$ 的零化子恰为 $\mathfrak p$。反过来，若商中有这样的元素，其生成的 $A/\mathfrak p$ 在 $\mathfrak p$ 处非零，故商、继而 $E$ 在该处都非零。

**(b)** 按 (a) 有 $F\subseteq F+Ax\subseteq E$，中间商为 $A/\mathfrak p$。Noether 条件给 $F$ 及 $E/(F+Ax)$ 有限生成，对二者用第 4 目定理 1 取素滤过，再把它们接到这一个中间商两侧，即为所求。

---
