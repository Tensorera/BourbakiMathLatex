## 题面

**第 10 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记号沿用第4节.IV，D $_{l}$ 型（l ≥ 2）。

**a)** 令 $x$ 与 $y$ 为 $\bigwedge^{l} \mathrm{V}$ 中由下式定义的元素

$$
x = e _ {1} \wedge \dots \wedge e _ {l - 1} \wedge e _ {l} \quad \text { and } \quad y = e _ {1} \wedge \dots \wedge e _ {l - 1} \wedge e _ {- l}.
$$

元素 x 是权为 $2\varpi_{l}$ 的本原元，y 是权为 $2\varpi_{l-1}$ 的本原元。$\bigwedge^{l}V$ 中由 x（分别地，y）生成的子模 X（分别地，Y）同构于 $\mathrm{E}(2\varpi_{l})$（分别地，$\mathrm{E}(2\varpi_{l-1})$）。通过计算维数证明 $\bigwedge^{l}V = X \oplus Y$；特别地，$\bigwedge^{l}V$ 是两个互不同构的单模之和。

**b)** 令 $e = e_{1} \wedge \cdots \wedge e_{l} \wedge e_{-1} \wedge \cdots \wedge e_{-l} \in \bigwedge^{2l}V$，并令 $\varPsi_{l}$ 为 $\varPsi$ 到 $\bigwedge^{l}V$ 上的扩张。设 $z \in \bigwedge^{l}V$。证明下列等价关系：

$$
z \in X \Longleftrightarrow z \wedge t = \Psi_ {l} (z, t) e \quad \text {   for   all   } t \in \bigwedge^ {l} V
$$

$$
z \in \mathrm{Y} \Longleftrightarrow z \wedge t = - \Psi_ {l} (z, t) e \quad \text {   for   all   } t \in \bigwedge^ {l} \mathrm{V}.
$$

（若以 $X'$ 与 $Y'$ 表示由右边定义的子空间，先证明 $X'$ 与 $Y'$ 在 $\mathfrak{g}$ 作用下稳定，且分别含有 $x$ 与 $y$。）

**c)** 假设 z 是纯元素（《代数学》第III章§11第13节），并以 $M_{z}$ 表示与之相伴的 V 的 l 维子空间。证明 $M_{z}$ 全迷向当且仅当 z 属于 X 或 Y。（利用下述事实：当 $M_{z}$ 全迷向时，存在一个正交变换把 $M_{x}$ 变到它；当 $M_{z}$ 不全迷向时，构造一个 l-向量 t 使得 $z \wedge t = 0, \Psi_{l}(z, t) = 1$，并应用上面的 b）。）当 $z \in X$（分别地，$z \in Y$）时，$\mathrm{M}_{x}/(\mathrm{M}_{x} \cap \mathrm{M}_{z})$ 的维数是偶（分别地，奇）整数，参见《代数学》第IX章§6习题18 d）。

**d)** 设 s 是 V 的一个正向（分别地，反向）相似变换。证明 $\bigwedge^{l}s$ 保持 X 与 Y 稳定（分别地，互换 X 与 Y）。

## 解答

**a)** 正根算子在 $x,y$ 上或杀掉逐个因子，或产生重复的楔因子，所以二者是给定最高权的向量。Weyl 公式对 $\lambda=(1,\ldots,1)$ 的差根因子全为一，和根因子的乘积为
$$
\prod_{i<j}\frac{2l-i-j+2}{2l-i-j}
=\prod_{a=1}^{l-1}\frac{2(2a+1)}{a+1}
=\frac12\binom{2l}{l}.
$$
末坐标变号的图对称给另一个最高权同维。两个最高权不同，其简单子模的直和维数已等于整个中次外幂。

**b)** 外积顶型与 $\Psi_l$ 都不变，所以两式右侧定义的空间稳定。对 $x$ 只需检验互补的负指标基向量的楔积，两个系数都是一。对 $y$，换最后一对 $e_l,e_{-l}$，顶外积相反而配对不变，给负号。故 $X,Y$ 分别包含于两空间，这两个空间相交为零（$\Psi_l$ 非退化），再用 a) 的维数即为等号。

**c)** 最大各向同性子空间可由 Witt 基变换送到 $M_x$。正交变换的行列式为正一或负一，按 b) 固定或交换这两个空间，故对应纯向量在 $X$ 或 $Y$。若 $M_z$ 不是全各向同性，选 $v\in M_z$ 使 $\Psi(\,\cdot\,,v)|_{M_z}\ne0$，再补齐为 $M_z^*$ 的一组基并由 $V$ 中向量表示之。它们的楔积 $t$ 满足 $z\wedge t=0$ 而 $\Psi_l(z,t)\ne0$，故排除两空间。若 $d=l-\dim(M_x\cap M_z)$，适配的 Witt 基把从 $M_x$ 到 $M_z$ 的变换写为保持 $M_x$ 的块变换和 $d$ 个双曲基对的交换。前者行列式为一，后者为 $(-1)^d$，给奇偶结论。

**d)** 若相似因子为 $c$，则 $\Psi_l$ 缩放 $c^l$，顶楔积缩放 $\det s$。所以 b) 两个符号各乘 $\det s/c^l$，直接相似为正，反向相似为负。

---
