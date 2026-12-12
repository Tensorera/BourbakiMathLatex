## 题面

**第 13 题** ¶

设 A 为 Noether 局部环。假设下列条件被满足 $^{1}$ ：

（GM） 对每个 Noether 局部 A-代数 B，存在一个 B-模 M，使得 $\mathfrak{m}_{\mathrm{B}}\mathrm{M}\neq\mathrm{M}$ 且 $\operatorname{prof}_{\mathrm{B}}(\mathrm{M})=\dim(\mathrm{B})$ 。

**a)** 设 P 为一个由平坦 A-模组成的、有限长度为 $\ell$ 的复形，使得 $\operatorname{Supp}(\mathrm{H}(\mathrm{P})) = \{\mathfrak{m}_{\mathrm{A}}\}$ 。证明有 $\ell \geqslant \dim(\mathrm{A})$ （利用 § 1 的习题 6） $^2$ 。

**b)** 设 B 为 Noether 环，$\rho: A \to B$ 为一个同态，$^a\rho: \operatorname{Spec}(B) \to \operatorname{Spec}(A)$ 为相应的映射，M 为一个有限生成 A-模。证明 $^a\rho^{-1}(\operatorname{Supp}(M))$ 在 $\operatorname{Spec}(B)$ 中的余维数 $\leqslant \mathrm{dp}_A(M)$ （把 $a$ ) 应用于复形 $L \otimes_A B_q$ ，其中 $q$ 是 $^a\rho^{-1}(\operatorname{Supp}(M))$ 的一个分支的极小素理想，而 L 是 M 的一个自由分解）。

**c)** 设 M、N 为有限生成 A-模，其中 $M \neq 0$ 。证明不等式

$$
\dim (N) \leqslant \mathrm{dp} _ {A} (M) + \dim (M \otimes_ {A} N)
$$

（相交定理：对整数 $d = \dim(M \otimes_{\mathrm{A}} N)$ 用归纳法推理。若 d = 0，把 b) 应用于环 B = A/Ann(M)；一般情形考虑 A 的一个对 N 以及对 M $\otimes_{A} N$ 正则的元素）。

**d)** 为使存在一个具有有限长度且有限投射维数的 A-模，必要且充分的是 A 为 Macaulay 环。

## 解答

**a)** (GM) 给 $\mathfrak m_A M\ne M$ 的深度 $\dim A$ 的模。用 §1 习题 6，得 $\ell\ge\dim A$。

**b)** 若 $\operatorname{pd}M=\infty$ 无需证明。否则取长度 $d$ 的自由分解 $L$（局部情形下有限投射模自由），对逆像的任一极小素点 $\mathfrak q$ 用 $L\otimes_A B_\mathfrak q$。其零阶非零（在该点用剩余域和 $M$ 的有限生成性检验）。全部同调支撑只在闭点，因为在逆像以外，$L$ 在 $A$ 的相应素点上分解零模，故局部为分裂正合，任意基变换后仍正合。用 (GM) 在 $B_\mathfrak q$ 上和 a)，得 $\dim B_\mathfrak q\le d$。

**c)** 设 $N\ne0$，令 $e=\dim(M\otimes_A N)$。在该张量模上取 $e$ 个参数 $y_1,\ldots,y_e$，置 $B=A/(\operatorname{Ann}N+(y_1,\ldots,y_e))$。$M$ 的支撑在 $\operatorname{Spec}B$ 中的逆像只剩闭点，按 b) 得 $\dim B\le\operatorname{pd}M$。另一方面模掉 $e$ 个元素最多降低 $e$ 维，故 $\dim B\ge\dim N-e$，合起来即所求。这也说明 $e=0$ 时应用 b) 的环应取 $A/\operatorname{Ann}N$。

**d)** 指非零有限长度模。若有这种有限投射维数的模，按 c) 取 $N=A$，得 $\dim A\le\operatorname{pd}M=\operatorname{prof}A$，于是 $A$ Macaulay。反方向取极大正则序列的商，Koszul 分解给有限投射维数且余模有限长度。

---
