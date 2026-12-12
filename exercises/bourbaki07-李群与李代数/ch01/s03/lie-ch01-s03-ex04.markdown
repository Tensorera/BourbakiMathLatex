## 题面

**第 4 题**

设 K 是一个域。令 g 为李 K-代数。

**(a)** 设 M、N 为 g-模，其中 N 是 K 上的有限维模。令 $(f_{j})_{1 \leqslant j \leqslant n}$ 为 N 在 K 上的一组基。若存在 M 中的元素 $e_{1}, \ldots, e_{n}$，不全为零，使得 $\sum_{i=1}^{n} e_i \otimes f_i$ 在 $\mathbf{M} \otimes \mathbf{N}$  中不变，则由 $\mathbf{M}_1$ 生成的 $\mathbf{M}$ 是 $e_i$，关于 $x_{\mathbf{M}}$ 稳定；若进一步 $\mathbf{N}$ 是单的，则 g 在 $\mathfrak{g}$ 上的表示 $\mathbf{M}_1$ 对偶于 g 在 $\mathfrak{g}$ 上的表示。$\mathbf{N}$ .

**(b)** 设 $M_{1}$ 、$M_{2}$、N、$N^{*}$ 是 K 上的有限维 g-模。设 $M_{1}$ 与 $M_{2}$ 是单的，且 g 在 N 和 $N^{*}$ 上的表示互为对偶。对于 g-模 $M_{1}$ 要同构于 $M_{2} \otimes N$  的一个 g-子模的充要条件是 $M_{2}$ 同构于 $M_{1} \otimes N^{*}$。（使用命题 4；考察 g 在 $M_{1}^{*} \otimes M_{2} \otimes N$ 上的表示，并将 (a) 应用于后者的对偶表示。）

## 解答

**(a)** 题给张量通过 $\operatorname{Hom}_K(N^*,M)\cong M\otimes N$ 对应映射 $f_i^*\mapsto e_i$。张量不变意味着该映射是 $\mathfrak g$-同态，故像 $M_1$ 稳定。若 $N$ 简单，则 $N^*$ 也简单，因为对偶表示中子模的湮灭子是 $N$ 的子模；非零映射遂是到其像的同构。

**(b)** 题面漏去末尾的“一个 $\mathfrak g$-子模”，原文要求 $M_2\hookrightarrow M_1\otimes N^*$。由简单性，$M_1\hookrightarrow M_2\otimes N$ 存在，当且仅当 $\operatorname{Hom}_{\mathfrak g}(M_1,M_2\otimes N)\ne0$。利用张量与对偶的伴随，这当且仅当 $\operatorname{Hom}_{\mathfrak g}(M_1\otimes N^*,M_2)\ne0$。因此正确的一般对偶结论是 $M_2$ 为 $M_1\otimes N^*$ 的商模。原文所说的子模结论在一般情形下有反例。取二维非交换李代数 $[h,x]=x$，在特征零域上取 $N=Ka+Kb$，令 $ha=a,\ hb=0,\ xb=a,\ xa=0$。取 $M_1=Ka$ 的一维特征 $h\mapsto1,x\mapsto0$，$M_2=K$ 平凡。则 $M_1\hookrightarrow N$，但 $M_2$ 嵌入 $M_1\otimes N^*$ 等价于 $N$ 有特征 $h\mapsto1,x\mapsto0$ 的商，而 $x b=a$ 强迫这样的商消去 $a$，故不存在。

---
