## 题面

**第 10 题**

设 $\rho: A \to B$ 为环同态。对于每个 $\mathfrak{p} \in \operatorname{Spec}(B)$，置

$$
\mathrm{d} (\mathfrak {p}) = \dim_ {\mathfrak {p}} \left(\mathbf {B} \otimes_ {\mathbf {A}} \kappa \left(\rho^ {- 1} (\mathfrak {p})\right)\right).
$$

本习题旨在证明，当 B 是有限生成的 A-代数时，映射 $p \mapsto d(p)$ 从 $\operatorname{Spec}(B)$ 到 $\mathbf{R}$ 是上半连续的（“Chevalley 定理”）。

记 $\delta \subset \mathbf{B} \otimes_{\mathbf{A}} \mathbf{B}$ 为典范 A-同态 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{B} \to \mathbf{B}$ 的核。对于每个整数 $r$，置

$$
\mathrm{P} _ {\mathbf {B} / \mathbf {A}} ^ {r} = (\mathbf {B} \otimes_ {\mathbf {A}} \mathbf {B}) / \delta^ {r}.
$$

称 B ⊗\_A B-代数 P $_{B/A}^{r}$ 为 r 阶主部代数。通过同态 b ↦ b ⊗ 1 将 B ⊗\_A B 看作 B-代数，于是对于每个 r，P $_{B/A}^{r}$ 是 B-代数，且典范商同态 P $_{B/A}^{r+1}$ → P $_{B/A}^{r}$ 定义出 B-代数的射影系统。

$^{1}$ 这是作为 $\kappa(\mathfrak{p})$ 上向量空间的维数。

**a)** 设 $p: \mathbf{A} \to \mathbf{A}'$ 为环同态。置 $\mathbf{B}' = \mathbf{B} \otimes_{\mathbf{A}} \mathbf{A}'$，并以 $q: \mathbf{B} \to \mathbf{B}'$ 表示典范同态。设 $r$ 为整数。证明唯一的 $\mathbf{B}'$-代数同态

$$
\mathbf {P} _ {\mathbf {B} / \mathbf {A}} ^ {r} \otimes_ {\mathbf {B}} \mathbf {B} ^ {\prime} \rightarrow \mathbf {P} _ {\mathbf {B} ^ {\prime} / \mathbf {A} ^ {\prime}} ^ {r}
$$

它将 $(b_{1} \otimes b_{2}) \otimes 1$ 的类（$b_{i} \in \mathbf{B}$）对应到 $q(b_{1}) \otimes q(b_{2})$ 的类，是一个同构。b) 设 S 为 B 的一个乘法子集。证明典范同态

$$
\mathrm{S} ^ {- 1} \mathrm{P} _ {\mathrm{B/A}} ^ {r} \rightarrow \mathrm{P} _ {\mathrm{S} ^ {- 1} \mathrm{B/A}} ^ {r}
$$

是一个同构。

**c)** 假设 B 是有限表示的 A-代数，即同构于 $\mathrm{A}[\mathrm{T}_{1},\ldots,\mathrm{T}_{n}]$ 对某个有限生成理想的商。证明对于每个 $r\in\mathbf{N}$，$\mathbf{P}_{\mathrm{B}/\mathrm{A}}^{r}$ 是有限表示的 B-模。对于每个 $\mathfrak{p}\in\operatorname{Spec}(\mathbf{B})$，置 $\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}]=\lim_{r}\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{r}\otimes_{\mathrm{B}}\kappa(\mathfrak{p})$。证明 $\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}]$ 是一个 $\kappa(\mathfrak{p})$-代数，它是局部且完备的，剩余域为 $\kappa(\mathfrak{p})$。令 $k\in\mathbf{N}$。证明集合 $\mathfrak{p}\in\operatorname{Spec}(\mathbf{B})$ 中满足 $\dim(\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}])\geqslant k$ 的元素构成 $\operatorname{Spec}(\mathbf{B})$ 的闭子集。（对于每个 $r\in\mathbf{N}$，令 $\mathrm{F}_{r,k}$ 为 $\mathfrak{p}$ 中满足 $\dim_{\kappa(\mathfrak{p})}(\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{r}\otimes\kappa(\mathfrak{p}))\geqslant\binom{r+k-1}{r-1}$ 的元素集合。我们将证明 $\mathrm{F}_{r,k}$ 是闭集（习题 9），从而 $\Phi_{k}=\bigcap_{r}\mathrm{F}_{r,k}$ 是闭集。然后应用 § 6, no. 3, 命题 6 的推论 2。）

**d)** 设 m 为 B 的一个理想，$\mu\subset(\mathrm{B/m})\otimes_{\mathrm{A}}\mathrm{B}$ 为典范映射 $(\mathrm{B/m})\otimes_{\mathrm{A}}\mathrm{B}\to\mathrm{B/m}$ 的核。证明有典范同构

$$
\mathrm{P} _ {\mathrm{B/A}} ^ {r} \otimes_ {\mathrm{B}} (\mathrm{B/m}) \rightarrow ((\mathrm{B/m}) \otimes_ {\mathrm{A}} \mathrm{B}) / \mu^ {r}.
$$

假设 A 为域，B 为有限生成的 A-代数，且 m 为 B 的极大理想。证明 $P_{B/A}^{\infty}[m]$ 同构于 $(B/m)\otimes_{A}B$ 在极大理想 $\mu$ 处的完备局部化。推出 $\dim(P_{B/A}^{\infty}[m])=\dim_{m}(B)$。（应用零点定理和 § 2, no. 3 的定理 1。注意 A 的扩张 B/m 包含于 A 的一个有限纯不可分扩张的有限伽罗瓦扩张中。）

**e)** 假设 B 为有限生成的 A-代数。设 $p \in \operatorname{Spec}(B)$。证明有

$$
\dim (\mathrm{P} _ {\mathrm{B/A}} ^ {\infty} [ \mathfrak {p} ]) = \dim \left(\mathrm{B} \otimes_ {\mathrm{A}} \kappa (\rho^ {- 1} (\mathfrak {p}))\right).
$$

首先注意对于每个 $r \in \mathbf{N}$，有 $\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\mathbf{r}} \otimes_{\mathbf{B}} \kappa(\mathfrak{p}) = (\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\mathbf{r}} \otimes_{\mathbf{B}} \mathbf{B}') \otimes_{\mathbf{B}'} \kappa(\mathfrak{p})$，这是通过置 $\mathbf{B}' = \mathbf{B} \otimes_{\mathbf{A}} \kappa(\rho^{-1}(\mathfrak{p}))$ 得到的，因而根据 $a$ )，有 $\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\infty}[\mathfrak{p}] = \mathbf{P}_{\mathbf{B}' / \kappa(\rho^{-1}(\mathfrak{p}))}^{\infty}[\mathfrak{p}\mathbf{B}']$。因此归约到 A 为域时证明等式

$$
\dim \left(P _ {B / A} ^ {\infty} [ p ]\right) = \dim_ {p} (B).
$$

注意当 p 为极大理想时，此等式由 d) 得出。一般地，设 $q_{1}, \ldots, q_{l}$ 为包含于 p 中的 B 的极小素理想。使用 Nullstellensatz 证明，存在 $V(p)$ 的稠密开集 U，使得对于属于 U 的每个极大理想 m，包含于 m 中的极小素理想都包含于 U。使用 c) 证明，缩小 U 后还可以假设对于每个 $p' \in U$，有 $\dim(\mathrm{P}_{\mathrm{B/A}}^{\infty}[\mathfrak{p}]) = \dim(\mathrm{P}_{\mathrm{B/A}}^{\infty}[\mathfrak{p}'])$。得出结论。）

**f)** 假设 B 为有限生成的 A-代数。证明函数 $\mathfrak{p} \mapsto \mathrm{d}(\mathfrak{p}) = \dim_{\mathfrak{p}} (\mathrm{B} \otimes_{\mathbf{A}} \kappa(\rho^{-1}(\mathfrak{p})))$ 是上半连续的。（当 B 有限表示时，使用 $e$ 和 $c$。一般地，B 具有形式 $\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]/\mathfrak{J}$。令 $\mathfrak{J}_{\alpha}$ 为 $\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]$ 中包含于 $\mathfrak{J}$ 的有限生成理想族，并按包含关系排序，置 $\mathrm{B}_{\alpha} = \mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]/\mathfrak{J}_{\alpha}$。对于每个 $\alpha$，有 $\operatorname{Spec}(\mathbf{B}) \subset \operatorname{Spec}(\mathrm{B}_{\alpha}) \subset \operatorname{Spec}(\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n])$，且 $\operatorname{Spec}(\mathbf{B}) = \bigcap \operatorname{Spec}(\mathrm{B}_{\alpha})$。对于每个 $\mathfrak{p} \in \operatorname{Spec}(\mathbf{B})$，置

$$
\mathrm{d} _ {\alpha} (\mathfrak {p}) = \dim_ {\mathfrak {p}} \left(\mathrm{B} _ {\alpha} \otimes \kappa \left(\rho^ {- 1} (\mathfrak {p})\right)\right).
$$

证明有 $d_{\alpha}(p) \geqslant d(p)$ 及 $d(p) = \inf_{\alpha} d_{\alpha}(p)$，这是根据 $\text{Spec}(\kappa(\rho^{-1}(p))[T_1, \ldots, T_n])$ 的诺特性。推出 $p \mapsto d(p)$ 是一个递减滤族上半连续函数的下确界。）

## 解答

以下 $r\ge1$；“第 $r$ 主部”按题文是模对角理想的 $r$ 次幂。记 $\dim_x X$ 为含 $x$ 的开邻域维数的下确界。在有限型域上谱中，它是经过 $x$ 的各不可约分支维数的最大值；特别对非闭点，它可以不同于局部环的 Krull 维数。题目 e) 第一式右端应带指定点 $\mathfrak p$。

**a)** $B'\otimes_{A'}B'\cong(B\otimes_A B)\otimes_A A'$。对角理想由 $1\otimes b-b\otimes1$ 生成，换基后仍生成新对角理想。因此把商按左 $B$-模换基至 $B'$，正得到新张量环模其对角理想幂；同构在生成元上为题述公式。

**b)** 在左侧局部化中，$s\otimes1$ 已为单位，而 $1\otimes s$ 与它相差模 $\delta^r$ 幂零的元素，所以也成为单位。这说明再局部化右因子不改变该商，所得恰是右侧主部。

**c)** 写 $B=A[x_1,\ldots,x_t]/(f_1,\ldots,f_s)$，用 $z_i=1\otimes\bar x_i-\bar x_i\otimes1$ 表示对角生成元。于是主部为
$$
B[\mathbf z]/\big((\mathbf z)^r,\,f_j(\bar{\mathbf x}+\mathbf z)\ (1\le j\le s)\big).
$$
先模 $(\mathbf z)^r$ 得有限自由 $B$-模，再模掉由有限组 $f_j$ 与有限个基单项式的乘积生成的子模，故有限表示。在 $\kappa(\mathfrak p)$ 上取各截断的极限，就是 $\kappa(\mathfrak p)[[\mathbf z]]$ 模这些有限方程，局部完备且剩余域为该域。每个截断的维数是此完备环 $R$ 的 $\ell(R/\mathfrak m^r)$。

由 Hilbert–Samuel 次数及标准分次 Noether 正规化，有
$$
\dim R\ge k \iff \ell(R/\mathfrak m^r)\ge \binom{r+k-1}{r-1}\quad\text{对一切 }r\ge1.
$$
具体地，若 $\dim R=d\ge k$，其标准分次相伴环在系数域无穷时可用 $d$ 个一次参数做正规化，故各次数的维数至少等于 $d$ 变量多项式环；有限域可先作纯超越换基，分次维数与 Krull 维数不变。反之 $d<k$ 时 Hilbert–Samuel 多项式次数不足，充分大的 $r$ 必不达界。由习题 9，各固定 $r$ 的集合闭，取交即得所称闭性。

**d)** 把第二张量因子保留、左因子模 $\mathfrak m$ 后，仍由对角差元生成 $\mu$，故张量后的商为题示商。若 $A=k$ 为域、$\mathfrak m$ 极大，$B/\mathfrak m=K$ 是有限域扩张。$K\otimes_k B$ 的 $\mu$ 是剩余域为 $K$ 的极大理想，各模 $\mu^r$ 的商已是局部（根为 $\mu$，剩余的每个非零元可用有限几何级数求逆），故对它们取极限正是所写完备局部化。其维数等同原局部环；下面的 e) 的域上证明也给它恰为 $\dim_{\mathfrak m}B$。

**e)** 基变换由 a) 化到 $A=k$ 为域的情形。记任意给定点的剩余域为 $K=\kappa(\mathfrak p)$，以 $Q$ 表示 $K\otimes_k B\to K$ 的核；d) 的截断与完备识别仍成立。我们证明该 $K$-有理点的局部环维数等于经过原点的最大分支维数。$B$ 的极小素 $\mathfrak l$ 的闭分支在换基后仍覆盖整个谱（其有限积是幂零），且换基的该分支过 $Q$ 当且仅当 $\mathfrak l\subseteq\mathfrak p$。对每个这样的 $D=B/\mathfrak l$，取 Noether 正规化 $k[\mathbf y]\hookrightarrow D$，变量数为 $d=\dim D$。$D$ 是有限无挠模，可清分母嵌入有限自由 $k[\mathbf y]$-模。换基到 $K$ 后仍无挠。因此 $K\otimes_k D$ 的极小素在 $K[\mathbf y]$ 上收缩为零（Noether 环的极小素由零因子组成），各整分支均有限整于 $K[\mathbf y]$，故等维 $d$。经过 $Q$ 的这些分支在该闭点有高度 $d$（域上有限型整代数的高度公式）。取所有经 $Q$ 分支的最大，得到 $\dim (K\otimes B)_Q=\dim_{\mathfrak p}B$；完备化不改变这个数。基换回来即为题旨。

**f)** $B$ 有限表示时，c) 与 e) 给 $\{d\ge k\}$ 闭，故上半连续。一般将方程理想写成其有限生成子理想的滤过并。对任一点及其基底剩余域，原纤维方程在 Noether 的多项式环中有限生成，且来自某一个有限阶段（各生成元只需有限多个原方程）。因此该点处 $d=\inf_\alpha d_\alpha$，各 $d_\alpha\ge d$ 由取闭子纤维。于是 $\{d\ge k\}=\bigcap_\alpha\{d_\alpha\ge k\}$ 在原谱上闭，得结论。

---
