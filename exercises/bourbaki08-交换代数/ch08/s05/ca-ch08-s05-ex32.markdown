## 题面

**第 32 题**

设 $k$ 为一个域，K 为 $k$ 的有限生成扩张，$n$ 为正整数，A、B 为两个形式光滑 $k$-代数，维数为 $n$，且 $\kappa_{A}$ 和 $\kappa_{B}$ 作为 $k$ 的扩张都同构于 K。拟证明 A、B 是同构的 $k$-代数。

**a)** 归约到 K 是 k 的有限纯不可分扩张的情形（习题 29, a)）。

**b)** 考虑 $C = A \hat{\otimes}_{k} B$，它是 $A \otimes_{k} B$ 关于理想的完备化代数

$$
\left(\mathbf {A} \otimes_ {k} \mathfrak {m} _ {\mathbf {B}}\right) + \left(\mathfrak {m} _ {\mathbf {A}} \otimes_ {k} \mathbf {B}\right).
$$

证明 C 是诺特、局部、完备且正则的 $k$-代数。（为证明最后一点，使用从 A 到 C 的典范同态 $\rho$。我们将证明它使 C 成为平坦的 A-模，且 $C \otimes_{\mathbf{A}} \kappa_{\mathbf{A}}$ 同构于 $\kappa_{\mathbf{A}} \otimes_{k} \mathbf{B}$。然后使用 p.96 习题 14。）

**c)** 证明 $\rho$ 在剩余域上诱导同构，并将 $m_{\mathbf{A}}/m_{\mathbf{A}}^{2}$ 单射到 $m_{\mathbf{C}}/m_{\mathbf{C}}^{2}$ 中。然后构造 $\pi$ 作为 $\rho$ 的一个回缩，它是 $k$-代数同态。证明 $\pi \circ \rho': B \to A$ 是 $k$-代数同构。（我们将从 B 到 C 的典范同态记为 $\rho'$。）

## 解答

**(a)** 先固定两个剩余域与 $K$ 的识别。可选一个在 $K$ 中的有限生成可分子扩张 $F/k$，使 $K/F$ 有限纯不可分，并使 $A,B$ 同时成为形式光滑的 $F$-代数，证明如下。在特征零时取 $F=K$，用习题 29(a) 选截面，再由习题 31(a) 得到形式光滑性。以下设特征为 $p>0$。

令 $k_\infty=k^{p^{-\infty}}$，取合成域 $K_\infty=Kk_\infty$。它是完全域 $k_\infty$ 的有限生成扩张。$\Omega_{K_\infty/k_\infty}$ 由 $K$ 中元素的微分张成，故可选 $t_1,\ldots,t_d\in K$ 使它们的微分为基。它们是 $K_\infty/k_\infty$ 的分离超越基，因而也是 $K/k$ 的超越基。取 $F$ 为 $k(t_1,\ldots,t_d)$ 在 $K$ 中的最大可分子扩张，便有 $F/k(t_1,\ldots,t_d)$ 有限可分、$K/F$ 有限纯不可分。将 $t_i$ 任意提升至 $A$ 及 $B$，这些提升定义 $k(t_1,\ldots,t_d)$ 的嵌入，因为每个非零分母在剩余域中非零，故在环中可逆。再用 Hensel 引理提升有限可分扩张 $F/k(t_1,\ldots,t_d)$ 的一个原始元的简单根，从而将 $F$ 嵌入两环，并提升原剩余域包含。

验证这些 $F$-结构形式光滑。由习题 30，只需考虑有限纯不可分扩域 $F'/F$。对某个 $q=p^e$ 和某个有限纯不可分 $k_0/k$，有
$$
F'\subseteq Fk_0(t_1^{1/q},\ldots,t_d^{1/q}).
$$
确实，对有限可分扩张 $F/k(t_1,\ldots,t_d)$，有 $F^{1/q}=F k^{1/q}(t_1^{1/q},\ldots,t_d^{1/q})$，由可分与纯不可分线性无交及 Frobenius 比较两边次数即可得到，再收集有限个所需的 $k^{1/q}$ 元素。

$A_0=A\otimes_k k_0$ 是正则局部环，由纯不可分性其剩余域为 $Kk_0$。扩张 $A_0$，加入 $d$ 个变量 $U_i$ 并令 $U_i^q=\tilde t_i$，其中 $\tilde t_i$ 为选定的提升。这个代数在 $A_0$ 上有限自由，且其闭纤维是域：$t_i$ 在 $K_\infty$ 上加入这些根的次数为 $q^d$，因为 $K_\infty$ 有限可分于 $k_\infty(t_1,\ldots,t_d)$，与这个纯不可分扩张线性无交。因此在较小域 $Kk_0$ 上根扩张的次数也为 $q^d$。所以所得代数局部、极大理想由 $A_0$ 的极大理想生成，且维数与 $A_0$ 相同，故正则。由 $F/k(t_1,\ldots,t_d)$ 的可分性，它正是 $A\otimes_F Fk_0(t_1^{1/q},\ldots,t_d^{1/q})$。沿忠实平坦扩域下降，即得 $A\otimes_F F'$ 正则。对 $B$ 同理。这证明可把底域换成 $F$，完成归约。

**(b)** 以下 $K/k$ 有限纯不可分。记 $\mathfrak m=\mathfrak m_A,\mathfrak n=\mathfrak m_B$。因为 $\mathfrak m\otimes B+A\otimes\mathfrak n$ 的幂与两边分别取幂相加的滤过共尾，
$$
C=\varprojlim_{a,b} (A/\mathfrak m^a)\otimes_k(B/\mathfrak n^b)
 \simeq \varprojlim_b A\otimes_k(B/\mathfrak n^b).
$$
后一同构用了 $B/\mathfrak n^b$ 的有限 $k$-维数及 $A$ 的完备性。为每个向下的 $k$-向量空间映射 $B/\mathfrak n^{b+1}\to B/\mathfrak n^b$ 选线性分裂。作为 $A$-模，$C$ 于是是有限秩自由模的直积。Noether 环上自由模的直积平坦：用有限生成理想检测平坦性，而这些理想有限呈示，和直积的张量可逐分量计算。故 $A\to C$ 平坦。同一表示表明模去 $\mathfrak m C$ 可逐分量计算（$\mathfrak m$ 有限生成），所以
$$
C/\mathfrak m C\simeq\varprojlim_b K\otimes_k(B/\mathfrak n^b)=K\otimes_k B.
$$

取 $y_1,\ldots,y_n\in B$ 生成 $\mathfrak n$，并取一组 $K/k$ 的向量空间基的提升 $\beta_1,\ldots,\beta_e\in B$。$C$ 在 $A[[Y_1,\ldots,Y_n]]$ 上有限，其中 $Y_i\mapsto y_i$，且可用 $\beta_j$ 生成。确实，逐次在 $A\otimes_k (B/\mathfrak n^b)$ 中逼近：次数 $b$ 的差由 $A\otimes_k(\mathfrak n^b/\mathfrak n^{b+1})$ 给出，后者由 $\beta_j y^\alpha$（$|\alpha|=b$）的像生成。相容的各次逼近合成所需形式级数。故 $C$ Noether，并对 $(\mathfrak m,\mathfrak n)C$ 完备，因为它是完备 Noether 局部环 $A[[Y]]$ 的有限模。模去此理想得到 $K\otimes_k K$，它是只有一个素理想且剩余域为 $K$ 的 Artin 局部环。因此 $C$ 局部，且此理想的幂和其极大理想幂共尾，说明 $C$ 为完备局部环。

由 $B$ 形式光滑，闭纤维 $K\otimes_k B$ 正则。它是有限整局部扩张，维数等于 $\dim B=n$。$A$ 也正则，故平坦局部判据（习题 14）说明 $C$ 正则且维数为 $2n$。交换 $A,B$ 时同样可用这一论证。

**(c)** 上面已知两个同态均在剩余域上诱导同构。由 $A\to C$ 的闭纤维正则且维数 $n$，将 $A$ 的 $n$ 个坐标及纤维的 $n$ 个坐标的提升合在一起，得到 $C$ 的极大理想的 $2n$ 个生成元。因 $C$ 正则且维数 $2n$，它们的像是其余切空间的基。因此 $\rho$ 在余切空间上单射，$\rho'$ 也同样单射。

记这两个余切空间的像为 $U,V$，它们是 $C$ 的 $2n$ 维余切空间内两个 $n$ 维子空间。可取共同补空间 $W$：先取交的基，补出 $U,V$ 各自的基，把不在交中的对应基向量成对相加，再加入 $U+V$ 在整个空间的补空间的基。所得空间同时和 $U,V$ 互补。选 $w_1,\ldots,w_n\in\mathfrak m_C$ 提升其一组基，定义
$$
A[[T_1,\ldots,T_n]]\longrightarrow C,\qquad T_i\longmapsto w_i.
$$
它在剩余域上是同构，在线性分次上也同构，因为 $W$ 补 $U$。两边都是完备正则局部环，极大理想的关联分次环皆为剩余域上的多项式环，所以该映射在所有分次上同构，进而是同构。取其逆再令全部 $T_i=0$，得到 $k$-同态回缩 $\pi:C\to A$。在余切空间上 $\pi$ 的核即 $W$，故 $\pi\circ\rho'$ 在余切空间上同构，也在剩余域上同构。再次使用完备正则局部环的关联分次判据，得到 $\pi\circ\rho':B\to A$ 是 $k$-同构。这完成归约后的证明，也给出原 $k$-结构上的同构。

---
