## 题面

**第 20 题** ¶

第 4 节的约定除非另有说明均有效。

令 g 为李代数，U 为其包络代数。

**(a)** 令$\mathfrak{g}'$为$\mathfrak{g}$的理想，$\mathrm{U}' \subset \mathrm{U}$为其包络代数，$x \in \mathfrak{g}$以及$a_1, \ldots, a_n$为 U 中的元素。假设$a_i = x$对指标$j_1, \ldots, j_n$成立，并且$a_i \in \mathrm{U}'$对其他指标成立（令$k_1, \ldots, k_q$为这些指标，且满足$k_1 < k_2 < \cdots < k_q$）。那么$a_1 a_2 \ldots a_n - x^p a_{k_1}a_{k_2} \ldots a_{k_q}$是形如$x^p b$的项之和，其中$b \in \mathrm{U}'$且$p' < p$。（对$p$作归纳。）

**(b)** 此后设 g 为幂零李代数，K 的特征为 0。令 g' 为 g 中余维 1 的理想，U' 为其包络代数，x 为 g 中不属于 g' 的元素，U₀（分别为 U₀'）为 U（分别为 U'）中被 g 的一组导子 b 湮灭的子代数（这些导子延拓为 U 的导子，并将 g 映入 g'）。假设 U₀ 包含于 U 的中心且 U₀ ≠ U'。证明存在 a₁ ∈ U₀'、a₂ ∈ U'，使得 a₁ ≠ 0 且 a = xa₁ + a₂ ∈ U₀。（令 xᵐbₘ + xᵐ⁻¹bₘ₋₁ + ⋯ + b₀ ∈ U₀，其中 bₘ、…、b₀ 属于 U'，且 m>0，bₘ ≠ 0。利用⟨a⟩证明：对 g 的每个导子 D ∈ b，都有 Dbₘ = 0，m(Dx)bₘ + Dbₘ₋₁ = 0，从而 D(mxbₘ + bₘ₋₁) = 0。）证明 U₀ 包含于其分式域中的代数 K[a, a₁⁻¹, U₀']，该代数由 a、a₁⁻¹、U₀' 生成（可由 § 2 定理 1 的推论 7 构造）。推出 U₀ 的分式域是由 a 和 U₀' 生成的域。证明 a 在 K(U₀') 上超越。

**(c)** 令$\{0\} = \mathfrak{g}_0 \subset \mathfrak{g}_1 \subset \cdots \subset \mathfrak{g}_n = \mathfrak{g}$为$\mathfrak{g}$的维数分别为$0, 1, \ldots, n$的理想序列。令$x_j$为$\mathfrak{g}_j$中不属于$\mathfrak{g}_{j-1}$的元素。令$j_1 < j_2 < \cdots < j_n$为满足以下条件的指标$j$：存在$\mathrm{U}^j$（$\mathfrak{g}_j$的包络代数）中的$\mathrm{U}_0$（$\mathrm{U}$的中心），它不属于$\mathrm{U}^{j-1}$。根据 (b)，存在$a_{j_1} \in \mathrm{U}_0 \cap \mathrm{U}^{j_1}$和$a_{j_2} \in \mathrm{U}^{j_2-1}$，满足$a_{j_1} \neq 0$且$a_j = x_j a_{j_1} + a_{j_2} \in \mathrm{U}_0 \cap \mathrm{U}^{j}$。对$n$作归纳证明：

$$
\mathrm{U} _ {0} \subset \mathrm{K} [ a _ {j _ {1}}, \dots , a _ {j _ {q}}, a _ {j _ {1}} ^ {- 1}, \dots , a _ {j _ {q}} ^ {- 1} ]
$$

并且$U_{0}$的分式域由代数独立元$a_{j_{1}},\ldots,a_{j_{q}}$生成。特别地，U 中心的分式域是 K 的纯超越扩张。

## 解答

**(a)** $[x,U']\subseteq U'$，因为 $\mathfrak g'$ 为理想，而交换子满足 Leibniz 法则。要把所有 $x$ 移到左边，在每个相邻逆位用 $bx=xb+[b,x]$（$b\in U'$）改写。第一项移动了一个 $x$，保持其余因子的相对次序；第二项少了一个 $x$。按 $x$ 的数目及逆位数归纳，得到首项 $x^p a_{k_1}\cdots a_{k_q}$ 及只含较小 $x$ 指数的余项。

**(b)** 原文假设 $U_0\not\subseteq U'$。按 PBW，每个元素唯一写成 $\sum x^i b_i$（$b_i\in U'$）。取一 $U_0$ 中正 $x$ 次数的元素 $u=\sum_{i=0}^m x^i b_i$，其中 $b_m\ne0$。若 $D$ 是题给导子，则 $D(U')\subseteq U'$。在 $D(u)=0$ 中比较 $x^m,x^{m-1}$ 系数，用（a）得到
$$
Db_m=0,\qquad m(Dx)b_m+Db_{m-1}=0.
$$
所以取 $a_1=mb_m,\ a_2=b_{m-1}$，得 $a=xa_1+a_2\in U_0$，且 $a_1\in U_0'\setminus\{0\}$。

$U_0$ 是交换整环，因为它包含于中心且 $U$ 由 PBW 无零因子。对任一 $v\in U_0$ 的首系数 $c_m$ 同样有 $c_m\in U_0'$。$a_1$ 为中心元，由（a）知 $a_1^m v-c_m a^m$ 的 $x$ 次数小于 $m$。以次数归纳，除以 $a_1^m$ 即得 $U_0\subseteq K[a,a_1^{-1},U_0']$，而次数零部分恰为 $U_0'$。因此分式域是 $K(U_0')(a)$。若 $a$ 满足 $K(U_0')$ 上的多项式关系，清除分母后，最高次项的 $x$ 首系数是非零的系数乘 $a_1^m$，由整环性仍非零，矛盾。

**(c)** 令 $U_0^j=Z(U)\cap U^j$，将 $U_0^0=K$ 纳入。因 $\mathfrak g$ 幂零，它在一维商 $\mathfrak g_j/\mathfrak g_{j-1}$ 上的伴随作用为零，故各内导子把 $\mathfrak g_j$ 映入 $\mathfrak g_{j-1}$。把它们限制于 $\mathfrak g_j$，在 $U^j$ 上的公共零空间正是 $U_0^j$，因为 $\mathfrak g$ 生成 $U$。若 $U_0^j=U_0^{j-1}$ 无须添元；否则（b）给出 $a_j=x_ja_{j,1}+a_{j,2}$，其中 $a_{j,1}\in U_0^{j-1}\setminus\{0\},\ a_{j,2}\in U^{j-1}$，且
$$
U_0^j\subseteq K[a_j,a_{j,1}^{-1},U_0^{j-1}],\qquad
K(U_0^j)=K(U_0^{j-1})(a_j).
$$
扫描原文的逆元下标是 $a_{j_1,1}^{-1},\ldots,a_{j_q,1}^{-1}$。逐层代入第一个包含式即得所列生成环包含最终中心。由第二式以及每个新 $a_j$ 对前一步分式域超越，最终分式域是以 $a_{j_1},\ldots,a_{j_q}$ 为超越基的纯超越扩张。

---
