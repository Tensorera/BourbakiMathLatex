## 题面

**第 5 题**

**a)** 设 $k$ 为一个域，R 为一个有限次的 $k$ -代数。为使 R 是 Gorenstein 环，必要且充分的是 R-模 $\mathrm{Hom}_{k}(\mathrm{R}, k)$ 是秩为 1 的自由模（化为 R 是局部的情形，并注意 R-模 $\mathrm{Hom}_{k}(\mathrm{R}, k)$ 是内射的且含有一个同构于 $\kappa_{\mathrm{R}}$ 的子模；另一个证明见 § 8, 第 6 节，命题 5 的推论）。

**b)** 假设上述条件成立，且代数 R 是 N 型分次的，其中 $R_{0} = k$ 。设 s 为使 $R_{s} \neq 0$ 的最大整数。证明 $R_{s}$ 在 k 上的维数为 1，且等于 R 的底座；对每个非零的 k-线性形式 $\ell$ （在 $R_{s}$ 上），k-双线性形式 $(x, y) \mapsto \ell(xy)$ （在 $R_{i} \times R_{s- i}$ 上）对每个 i 诱导从 $R_{i}$ 到 $\operatorname{Hom}_{k}(R_{s-i}, k)$ 的一个同构。

**c)** 设 A 为 Noether 环，B 为一个作为有限型平坦模的 A-代数。证明下列条件等价：

**(i)** B-模 $\operatorname{Hom}_{\mathrm{A}}(\mathbf{B},\mathbf{A})$ 是秩为 1 的投射模；

**(ii)** 对 A 的每个极大理想（相应地，素理想）$\mathfrak{p}$ ，环 $\kappa(\mathfrak{p})\otimes_{\mathrm{A}}\mathrm{B}$ 是 Gorenstein 环。

当 B 是 Gorenstein 环时，这些条件特别地被满足。

## 解答

**a)** 有限 $k$-代数是有限个 Artin 局部因子的直积，取 $k$-对偶与该分解相容。局部时 $D=\operatorname{Hom}_k(R,k)$ 在 $R$ 上内射，因为 $\operatorname{Hom}_R(-,D)\simeq\operatorname{Hom}_k(-,k)$。其 socle 是剩余域的 $k$-对偶，作为该剩余域上的向量空间是一维。若 $D\simeq R$，则 $R$ 的类型为一，故 Gorenstein。反过来，取一个在 $R$ 的一维剩余域 socle 上不全为零的 $k$-线性形式 $\ell$。映射 $r\mapsto(s\mapsto\ell(rs))$ 的核是理想；若非零，会交 socle 并包含整条剩余域线，与 $\ell$ 的选择矛盾。因此该映射单射，同 $k$ 维数便为同构。

**b)** 正次数理想为极大理想，最高非零分次被它杀掉，所以包含于一维 socle，因而相等。扩张 $\ell$ 为其余分次为零的线性形式。a) 的乘积型非退化，而且不同分次只在次数相加为 $s$ 时能配对。故各对分次上的配对分别完美。

**c)** $B$ 作为有限平坦 $A$-模局部自由，故 $D=\operatorname{Hom}_A(B,A)$ 的对偶与纤维换基相容。(i) 代入纤维后依 a) 得 (ii)。反向，在每个 $A_\mathfrak p$ 上，有限代数 $B_\mathfrak p$ 是半局部，纤维对偶依 a) 在整个纤维环上自由秩一。提升其生成元得到 $B_\mathfrak p\to D_\mathfrak p$，模 $\mathfrak p$ 为同构。两边都是同秩有限自由 $A_\mathfrak p$-模，故此映射为同构。因而 $D$ 在 $B$ 上局部自由秩一。

若 $B$ Gorenstein，在任一纤维素点局部化，得到平坦局部映射 $A_\mathfrak p\to B_\mathfrak q$，后者 Macaulay 类型一。维数、深度加和公式使基环及纤维均 Macaulay，而 §1 习题 16 的类型乘积给纤维类型一（在该纤维环及作为 $B_\mathfrak q$ 的模的类型相同，可同取一段正则参数后比较 socle）。故 (ii) 成立。

---
