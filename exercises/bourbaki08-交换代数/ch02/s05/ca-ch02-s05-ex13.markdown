## 题面

**第 13 题** ¶

设 A 是一个（交换）环，B 是一个 A-代数（不必交换）。假设 A-模 B 是忠实的，且由有限多个元素 $b_i$ （ $1 \leqslant i \leqslant n$ ）生成；回忆 $B^0$ 表示 B 的反代数，并且 A-代数

B $\otimes_{\mathbf{A}}\mathbf{B}^{0}$ 到 A-代数 $\operatorname{End}_{\mathbf{A}}(\mathbf{B})$ 有一个典范同态，它把 $b\otimes b'$ 映为自同态 $z\mapsto bzb'$ 。

**(a)** 证明下列两个条件等价：

$(\alpha)$ 诸 $b_{i}$ 组成 A-模 B 的基，且典范同态 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{B}^{0} \to \operatorname{End}_{\mathbf{A}}(\mathbf{B})$ 是双射。

(β) 矩阵 $U = (u_{ij})$ （满足 $u_{ij} = b_j b_i$ ）在 $\mathbf{M}_n(\mathbf{B})$ 中可逆。

**(b)** 进一步假设 A 是以 m 为极大理想的局部环；设 $\beta_{i}$ 表示 $b_{i}$ 在 B/mB 中的典范像。证明：条件 ( $\alpha$ ) 与 ( $\beta$ ) 这时等价于下列每个条件：

(γ) 诸 $\beta_{i}$ 组成 A/m-模 B/mB 的基，且 B/mB 是一个单中心 A/m-代数（《代数》第 VIII 章 § 5 第 4 节）。

(δ) 矩阵 $(\beta_{j}\beta_{i})$ 在 $\mathbf{M}_{n}(\mathrm{B}/\mathrm{mB})$ 中可逆。

（为证明 (δ) 蕴含 (β)，利用 mB 包含于 B 的 Jacobson 根这一事实，以及《代数》第 VIII 章 § 6 习题 5。）

## 解答

**(a)** 令 $F:B^n\to\operatorname{End}_A(B)$ 将 $(z_j)$ 送到 $x\mapsto\sum_j b_j x z_j$，令 $E$ 是在 $(b_i)$ 处求值的映射到 $B^n$。因为 $b_i$ 生成，$E$ 单射。复合 $EF$ 是右 $B$-模 $B^n$ 上的左矩阵乘法，矩阵即 $U=(b_jb_i)_{ij}$。若 $(\alpha)$，$E$ 双射，且用第一张量因子的基 $(b_j)$，$F$ 正是典范同态的底层映射，所以 $EF$ 双射。这等价于 $U$ 可逆。

若 $U$ 可逆，则由 $EF$ 双射知 $E$ 满射；结合原有单射，$E$ 双射，从而 $F$ 也双射。若 $\sum_i a_i b_i=0$，取由 $E$ 满射给出的线性映射 $b_i\mapsto\delta_{ij}1_B$，得 $a_j1_B=0$。$B$ 忠实使 $A\to B$ 单射，故全部 $a_j=0$。于是 $b_i$ 为基，按前面的识别，$F$ 双射正是典范同态双射，证得 $(\alpha)$。

**(b)** $(\beta)\Rightarrow(\delta)$ 由取商。反之若矩阵模 $\mathfrak m$ 可逆，则在有限生成 $A$-模 $\mathbf M_n(B)$ 上，左、右乘 $U$ 模 $\mathfrak m$ 都满射，Nakayama 给实际满射，于是 $U$ 有左右逆并可逆。这个论证也表明 $\mathfrak m B\subset J(B)$：对其中的 $x$ 及任意 $y\in B$，$1-yx$ 的左右乘模 $\mathfrak m$ 都是恒等，故它可逆。

在域 $k=A/\mathfrak m$ 上，已证 (a) 使 $(\delta)$ 等价于 $\beta_i$ 成为基且包络代数作用同构。对有限维 $k$-代数 $D=B/\mathfrak mB$，包络作用同构等价于 $D$ 单中心。若作用为全部 $\operatorname{End}_k(D)$，则 $D$ 作为双模简单，且与所有线性算子交换的算子仅是标量，所以其中心为 $k$。反之若 $D$ 单中心，它作为包络代数模简单，且其自同态环就是中心 $k$；由有限维 Jacobson 稠密性定理，包络作用的像为全部 $\operatorname{End}_k(D)$。两边都有维数 $(\dim_kD)^2$，故作用是同构。这即给出 $(\gamma)\Leftrightarrow(\delta)$。

---
