## 题面

**第 2 题**

设 A 为 Noether 环，M 为一个 A-模，它具有一个由有限生成自由模组成的有限自由分解 (L, p)。

**a)** 证明对 A 的每个素理想 p，有

$$
\sum_ {i \geqslant 0} (- 1) ^ {i} \operatorname{rg} _ {\mathrm{A}} (\mathrm{L} _ {i}) = \sum_ {i \geqslant 0} (- 1) ^ {i} \left[ \operatorname{Tor} _ {i} ^ {\mathrm{A}} (\mathrm{M}, \kappa (\mathfrak {p})): \kappa (\mathfrak {p}) \right] = \sum_ {i \geqslant 0} (- 1) ^ {i} \left[ \operatorname{Ext} _ {\mathrm{A}} ^ {i} (\mathrm{M}, \kappa (\mathfrak {p})): \kappa (\mathfrak {p}) \right];
$$

用 $\chi(\mathrm{M})$ 表示这个整数。

**b)** 证明有 $\chi(M) \geqslant 0$ （考虑一个与 A 相伴的理想 $\mathfrak{p}$ ）。

**c)** 证明下列条件等价：

**(i)** $\chi (\mathbf{M}) = 0$

**(ii)** M 的零化子不化为零；

**(iii)** M 的零化子含有一个可消去元素。

（若 $\chi(M) = 0$ ，证明 $M_{\mathfrak{p}}$ 为零（对每个 $\mathfrak{p} \in \operatorname{Ass}(A)$ ）；若 $\chi(M) > 0$ ，类似地证明 Ann(M) 的零化子含有一个可消去元素，这蕴含 Ann(M) = 0。）

## 解答

**a)** 在 $\kappa(\mathfrak p)$ 上，有限维复形的 Euler 特征等于同调维数交替和；其链项维数即自由秩。其对偶就是计算题中 Ext 的余复形，Euler 特征相同。

**b)** 在 $\mathfrak p\in\operatorname{Ass}(A)$ 处，$\operatorname{prof}(A_\mathfrak p)=0$。若 $M_\mathfrak p$ 非零，则 Auslander–Buchsbaum 公式使它投射维数为零，故自由；若为零也可看作秩零自由模。a) 表明 $\chi(M)$ 就是这个秩，因而非负。

**c)** 若 $\chi(M)=0$，b) 使 $M$ 在所有相伴素点处为零。因 $M$ 有限生成，$\operatorname{Ann}M$ 不含于任何这些相伴素理想。素避从零化子中取一个避开所有相伴素理想的元，即非零因子。反之若 $\chi(M)>0$，$M_\mathfrak p$ 在每个相伴点都是正秩自由模，所以其零化子在该处为零。任何 $A$ 的非零子模都在某个 $A$ 的相伴点处非零（取其相伴素点），所以 $\operatorname{Ann}M=0$。由此以及非零因子必非零，得到三个条件等价。

---
