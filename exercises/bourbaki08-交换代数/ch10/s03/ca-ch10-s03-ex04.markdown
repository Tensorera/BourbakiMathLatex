## 题面

**第 4 题**

设 A 为 Noether 环，M 为一个非零的有限生成 A-模。有 grade(M) ≤ dpA(M)；若等号成立，则称 M 是完满的。

**a)** 设 d 为整数；证明下列条件等价：

**(i)** A-模 M 是投射维数为 d 的完满模；

**(ii)** 有 $\operatorname{Ext}_{\mathrm{A}}^{p}(\mathrm{M},\mathrm{A}) = 0$ （对 $p\neq d$ ）

**(iii)** 对 M 的支撑集中的每个素理想（相应地，极大理想）$\mathfrak{p}$ ，$\mathrm{A}_{\mathfrak{p}}$ -模 $\mathrm{M}_{\mathfrak{p}}$ 是投射维数为 $d$ 的完满模。

（先证明 (i) 与 (ii) 的等价性。）

**b)** 设 J 为 A 的由一个完全割序列生成的理想，并设 m 为一个整数 $\geqslant 1$ 。证明 A-模 $A/J^{m}$ 是完满的。

**c)** 若 M 是完满的，则它的相伴素理想是使 $\text{prof}(A_{\mathfrak{p}}) = \text{dp}_{\mathrm{A}}(M)$ 的那些理想 p。

**d)** 对每个投射维数为 d 的完满模 N，令 $\mathrm{N}^{\prime} = \mathrm{Ext}_{\mathrm{A}}^{d}(\mathrm{N}, \mathrm{A})$ 。证明 $N^{\prime}$ 是完满的，其投射维数为 d，且 $(\mathrm{N}^{\prime})^{\prime}$ 同构于 N（考虑 N 的一个投射分解）。我们有 $\mathrm{Ass}(\mathrm{N}^{\prime}) = \mathrm{Ass}(\mathrm{N})$ 。

**e)** 设 $x$ 为 A 的根中的一个非零因子，使得乘法映射 $x_{\mathrm{M}}$ 是单射。为使 A-模 M 是投射维数为 $d$ 的完满模，必要且充分的是 (A/xA)-模 M/xM 也是完满的。

**f)** 投射维数有限的 Macaulay 模是完满的（化为局部情形，并对 dim(M) 用归纳法论证）。

**g)** 若 A 是 Macaulay 环，则完满模恰是投射维数有限的那些 Macaulay 模。

## 解答

**a)** 需在 (ii) 增加 $M$ 投射维数有限。缺少这一点时，Artin Gorenstein 环 $k[\epsilon]/(\epsilon^2)$ 的模 $k$ 满足正次 $\operatorname{Ext}(k,A)=0$，但其极小分解以 $\epsilon$ 为微分无限延伸。加上有限性后，最高非零 $\operatorname{Ext}^p(M,A)$ 的次数是投射维数（在极大点用极小自由分解后 Nakayama），最低非零次定义 grade，所以 (i) 等价于 (ii)。若 (i) 成立，局部化保持低次 Ext 消失，且有限非零模在其支撑上有某个非零 Ext，故每处仍集中在 $d$。反之逐极大点检验有限生成 Ext 的消失及投射维数上界（第 $d$ 个 syzygy 在各极大点自由，故投射），得到 (i)。

**b)** 设完全割序列长 $r$。在 $V(J)$ 的素点局部化，该序列是极大理想中的正则序列，Koszul 给 $A/J$ 投射维数 $r$、grade $r$。正则序列的伴随分次定理给 $J^j/J^{j+1}$ 是 $A/J$ 上有单项式基的自由模。逐次扩张知 $A/J^m$ 的投射维数至多 $r$。又其支撑和 $A/J$ 相同，grade 由支撑计算仍为 $r$，故为完满。

**c)** 须在 $\operatorname{Supp}M$ 内取点。由 a)，在那里 $\operatorname{pd}M_\mathfrak p=d$。Auslander–Buchsbaum 给 $\operatorname{prof}M_\mathfrak p=\operatorname{prof}A_\mathfrak p-d$，等于零恰当 $\mathfrak p$ 相伴。

**d)** 取长度 $d$ 的有限投射分解并逐项对偶。由完满性，对偶复形只有末次的同调 $N'$，因此倒转次数后成为 $N'$ 的投射分解。再对偶恢复原分解，所以对偶 Ext 仍只在 $d$ 出现，且等于 $N$。按 a) 得完满性。$N$ 与 $N'$ 支撑相同（每个非零局部化都有非零末次 Ext），再由 c) 得同一相伴集。

**e)** $x$ 是环和模的非零因子，所以 $M$ 的自由分解模 $x$ 后仍是 $M/xM$ 的分解。局部极小分解模 $x$ 仍极小，且 $x$ 在 Jacobson 根中，因此原模与商的投射维数相同，可逐极大点检验。若 $M$ 完满，由 d) 和 c)，$x$ 在 $\operatorname{Ext}^d_A(M,A)$ 上也正则。对系数列 $0\to A\xrightarrow x A\to A/xA\to0$ 取 Ext，得到 $\operatorname{Ext}_{A/xA}^i(M/xM,A/xA)$ 仍只在次数 $d$ 非零。反向若模 $x$ 完满且投射维数 $d$，原模投射维数也是 $d$。长正合列使每个 $i<d$ 的 $\operatorname{Ext}^i_A(M,A)/x$ 为零，Nakayama 得原群为零，所以原模完满。

**f)** 在局部环中，$d=\operatorname{pd}M=\operatorname{prof}A-\dim M$。对 $\mathfrak p\in\operatorname{Supp}M$，深度局部化不等式给 $\operatorname{prof}A_\mathfrak p\ge\operatorname{prof}A-\dim(A/\mathfrak p)\ge d$。故 $\operatorname{grade}M\ge d$，于是等号。在一般环上此结论逐局部成立，整体完满还需支撑上局部投射维数相同。例如 $k[x,y]$ 上 $A/(x)\oplus A/(x-1,y)$ 的两部分支撑不交，各自局部 Macaulay，但整体 grade 为一，投射维数为二。

**g)** 当 $A$ 局部 Macaulay，$\operatorname{grade}M=\dim A-\dim M$，而 $\operatorname{pd}M=\dim A-\operatorname{prof}M$，故两数相等恰当 $M$ Macaulay。非局部情形按 f) 补上支撑上的常投射维数，或者将完满性也按各素点理解。

---
