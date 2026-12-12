## 题面

**第 9 题**

**(a)** 设 $(\mathfrak{a}_i)_{1 \leqslant i \leqslant n}$ 是环 A 的理想的一个有限族，这些理想两两互素，且没有哪个 $\mathfrak{a}_i$ 形如 $\mathfrak{bc} = \mathfrak{b} \cap \mathfrak{c}$ ，其中 $\mathfrak{b}$ 与 $\mathfrak{c}$ 是两个互素理想。若 $(\mathfrak{a}_j')_{1 \leqslant j \leqslant m}$ 是 A 的理想中另一个两两互素的族，使得 $\mathfrak{a}_1\mathfrak{a}_2 \ldots \mathfrak{a}_n = \mathfrak{a}_1'\mathfrak{a}_2' \ldots \mathfrak{a}_m'$ ，证明 $m \leqslant n$ ；若 $m = n$ ，则存在一个置换 $\pi$ （定义在 $[1, n]$ 上），使得 $a_i' = a_{\pi(i)}$ （对 $1 \leqslant i \leqslant n$ ） （利用命题 5 及《代数》第 VIII 章 § 1 习题 1 (d)）。

**(b)** 设 A 是 Noether 环。证明 A 的每个理想 $\mathfrak{a}$ 都等于有限多个两两互素理想的积，且其中没有一个是两个互素理想之积。（用反证法，在不具有此性质的理想所成的集合中考虑一个极大元。）

## 解答

这里的分解须理解为真理想的分解，并排除乘上单位理想 $A$ 的平凡分解，即“不能分解”指不能写成两个互素真理想的积。若在另一族中允许随意加入 $A$，题给 $m\le n$ 显然会被破坏。

**(a)** 记共同的积为 $\mathfrak a$。由中国剩余定理，两族给出
$$
A/\mathfrak a\simeq \prod_{i=1}^n A/\mathfrak a_i \simeq \prod_{j=1}^m A/\mathfrak a'_j .
$$
第一分解的每个因子只有幂等元 $0,1$。否则非平凡幂等元 $e$ 给出两个互素真理想 $(e),(1-e)$，其乘积为零，拉回便分解 $\mathfrak a_i$。第二分解的坐标单位给出 $m$ 个非零正交幂等元，和为 $1$。在第一分解中，每个幂等元都是若干个坐标单位之和，所以这 $m$ 个幂等元把 $n$ 个坐标分成 $m$ 个非空块，得 $m\le n$。若相等，每块是单坐标，且坐标投影的核相同，拉回到 $A$ 得两族只差置换。

**(b)** 若存在不能如此分解的理想，取其中极大者 $\mathfrak a$，利用 Noether 性。$A$ 可视为空积，故 $\mathfrak a$ 真；它本身不能作为不可分解的唯一因子，故可写成两个互素真理想 $\mathfrak b,\mathfrak c$ 的积。两因子严格包含 $\mathfrak a$，各自有题给分解。每个 $\mathfrak b$ 的分解因子包含 $\mathfrak b$，每个 $\mathfrak c$ 的分解因子包含 $\mathfrak c$，故两组任取一对都互素。合并这些分解即是 $\mathfrak a$ 的所求分解，矛盾。

---
