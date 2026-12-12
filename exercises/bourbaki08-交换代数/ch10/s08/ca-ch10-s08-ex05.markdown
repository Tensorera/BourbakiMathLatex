## 题面

**第 5 题**

设 A 为 Noether 局部环，I 为一个 Matlis A-模。对每个 A-模 M，用 D(M) 表示 Matlis 对偶 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{M},\mathrm{I})$。回顾用 $\mathrm{dpl}_{\mathrm{A}}(\mathrm{M})$ 表示 M 的平坦分解的长度的下确界（A, X, 第 202 页, 习题 7）。证明等式 $\mathrm{di}_{\mathrm{A}}(\mathrm{D}(\mathrm{M})) = \mathrm{dpl}_{\mathrm{A}}(\mathrm{M})$，$\mathrm{di}_{\mathrm{A}}(\mathrm{M}) = \mathrm{dpl}_{\mathrm{A}}(\mathrm{D}(\mathrm{M}))$。

## 解答

对于任意理想 $L\subset A$，由逐项 Hom–张量伴随和 $D$ 正合，
$$
\operatorname{Ext}^i(A/L,D(M))\simeq D(\operatorname{Tor}_i(A/L,M)).
$$
用 $A/L$ 的有限秩自由分解（$A$ Noether），逐项对偶还给
$$
\operatorname{Tor}_i(A/L,D(M))\simeq D(\operatorname{Ext}^i(A/L,M)).
$$
$D$ 能检出非零模。内射维数与平坦维数可分别由这些 Ext 与 Tor 的最高非零次数检验（Baer 判据和平坦性判据，再维数转移）。两个同构分别给所述两个等式，包括不有限的情形。

---
