## 题面

**第 6 题** ¶

设 A 为交换环，E 和 F 为两个 A-模，而 (E $_{n}$ )（分别为 (F $_{n}$ )）是 E（分别为 F）上由子 A-模组成的穷竭滤过。在张量积 G = E ⊗A F 上，考虑由 G $_{n}$ = ∑ $_{i+j=n}$ Im(E $_{i}$ ⊗A F $_{j}$ ) 组成的穷竭滤过。

**(a)** 证明复合典范同态

$$
\begin{array}{r l}&(\mathrm{E} _ {i} / \mathrm{E} _ {i + 1}) \otimes_ {\mathrm{A}} (\mathrm{F} _ {j} / \mathrm{F} _ {j + 1}) \rightarrow\\&\qquad (\mathrm{E} _ {i} \otimes_ {\mathrm{A}} \mathrm{F} _ {j}) / (\operatorname{Im} (\mathrm{E} _ {i} \otimes_ {\mathrm{A}} \mathrm{F} _ {j + 1}) + \operatorname{Im} (\mathrm{E} _ {i + 1} \otimes_ {\mathrm{A}} \mathrm{F} _ {j})) \rightarrow \mathrm{G} _ {i + j} / \mathrm{G} _ {i + j + 1}\end{array}
$$

是一个次数为 0 的分次同态（称为典范同态）$\operatorname{gr}(\mathbf{E}) \otimes_{\mathbf{A}} \operatorname{gr}(\mathbf{F}) \to \operatorname{gr}(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})$ 的限制，该同态为满射。

**(b)** 证明若 $\operatorname{gr}(\mathbf{E})$ 是平坦 A-模，则当 $\mathrm{E}_m / \mathrm{E}_n$ 时 A-模 $m \leqslant n$ 以及当 $\mathrm{E} / \mathrm{E}_n$ 时 $n \in \mathbf{Z}$ 都是平坦的。

**(c)** 以下假设 $\mathrm{gr}(\mathbf{E})$ 是平坦 A-模，且 $\mathbf{E}$ 是平坦 A-模（若 $(\mathbf{E}_n)$ 是离散滤过，第二个假设由第一个假设推出）。于是 $\mathrm{H}_{ij} = \mathrm{E}_i \otimes_{\mathbf{A}} \mathrm{F}_j$ 被典范地识别为 $\mathbf{G} = \mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 的子模（第一章，第 2 节，第 5 节，命题 4）。证明对于 $\mathbf{R}$ 的任意两个有限子集 $\mathbf{S}$、$\mathbf{Z} \times \mathbf{Z}$，

$$
\left(\sum_ {(i, j) \in \mathbf {R}} \mathrm{H} _ {i j}\right) \cap \left(\sum_ {(h, k) \in \mathbf {S}} \mathrm{H} _ {h k}\right) = \mathrm{H} _ {\sup (i, h), \sup (j, k)}\tag{*}
$$

其中第二个和式中的 $(i,j,h,k)$ 遍历 $R \times S$。（若 R 和 S 各自只含一个元素，使用第一章，第 2 节，第 6 节，命题 7。若 p 是 R 或 S 的元素中出现的指标 i 和 h 的最大值，q 是其中出现的指标 j 和 k 的最小值，考察 (*) 两边在典范同态

$$
\mathbf {E} \otimes_ {\mathbf {A}} \mathbf {F} _ {q} \rightarrow (\mathrm{E} / \mathrm{E} _ {p}) \otimes_ {\mathbf {A}} \mathbf {F} _ {q}
$$

下的像，并对 $\operatorname{Card}(\mathbf{R}) + \operatorname{Card}(\mathbf{S})$ 作归纳。）

**(d)** 由 (c) 推出 (a) 中定义的典范同态于是为双射。

## 解答

---
