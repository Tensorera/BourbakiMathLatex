## 题面

**第 24 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 I 是负整数的集合。对每个环 A、A 的每个幂零理想 $\mathfrak{n}$ 以及每个整数 $r \geqslant 0$，令 CW(A, $\mathfrak{n}$, r) 表示 $A^{\mathbf{I}}$ 中由这样的元素 $(a_{i})_{i \in I}$（满足 $a_{-n} \in \mathfrak{n}$，只要 $n \geqslant r$）所组成的子集。换言之，我们有

$$
\mathrm{CW} (\mathrm{A}, \mathfrak {n}, r) = \mathrm{A} ^ {\{0, - 1, \dots , 1 - r \}} \times \mathfrak {n} ^ {\{- r, - r - 1, \dots \}}.
$$

我们给 CW(A, $\mathfrak{n}$, r) 赋以乘积拓扑，其中每个因子 A 或 $\mathfrak{n}$ 都赋以离散拓扑。我们以 CW(A) 表示诸 CW(A, $\mathfrak{n}$, r) 的并，并给 CW(A) 赋以归纳极限拓扑。对这个拓扑而言，CW(A) 是豪斯多夫的，且 CW $^{u}$ (A)（参见习题 23）在 CW(A) 中稠密。CW(A) 的元素称为 A 的维特余向量。

**a)** 设 $t$ 是正整数，$\omega_0, \ldots, \omega_t$ 是满足 $\omega_0$ 非零且 $p^{t+1}$ 整除 $\sum_{i=0}^{t} p^i \omega_i$ 的正整数。则有 $\sum_{i=0}^{t} \omega_i \geqslant t(p-1) + p$。

**b)** 设 $\mathcal{A}$ 是环 $\mathbf{Z}[\mathbf{X},\mathbf{Y}]$，即关于两个未定元族 $\mathbf{X} = (\mathbf{X}_i)_{i\in I}$ 与 $\mathbf{Y} = (\mathbf{Y}_i)_{i\in I}$ 的多项式所成的环。对每个整数 $r\geqslant 0$，令 $\eta_r$ 表示 $\mathcal{A}$ 的由诸 $\mathrm{X}_{-n}$ 与 $\mathrm{Y}_{-n}$（$n\geqslant r$）生成的理想。设 $r$ 与 $s$ 是两个 $\geqslant 1$ 的整数。则有

$$
\mathrm{S} _ {m} \left(\mathrm{X} _ {- m}, \dots , \mathrm{X} _ {0}; \mathrm{Y} _ {- m}, \dots , \mathrm{Y} _ {0}\right) \equiv \mathrm{S} _ {m + 1} \left(\mathrm{X} _ {- m - 1}, \mathrm{X} _ {- m}, \dots , \mathrm{X} _ {0}; \mathrm{Y} _ {- m - 1}, \dots , \mathrm{Y} _ {0}\right)
$$

上式模 $\mathfrak{n}_r^s$ 成立：对每个整数 $m \geqslant r - 1$（若 $s < p$），以及对每个整数 $m \geqslant r - 1 + (s - p) / (p - 1)$（若 $s \geqslant p$）。（用权数的论证证明：两边的差是形如 $\mathbf{X}_{-m-1}^{u_0}\mathbf{Y}_{-m-1}^{v_0}\mathbf{X}_{-m}^{u_1}\mathbf{Y}_{-m}^{v_1}\ldots\mathbf{X}_0^{u_{m+1}}\mathbf{Y}_0^{v_{m+1}}$ 的项以整数为系数的线性组合，其中若令 $\omega_i = u_i + v_i$（对 $0 \leqslant i \leqslant m + 1$），则有 $\omega_0 \neq 0$ 且 $\sum_{i=0} p^i \omega_i = p^{m+1}$。利用

**c)** 设 A 是一个环，n 是 A 的一个幂零理想，r 是正整数，a、b 是 CW(A, n, r) 的两个元素。那么：

**(i)** 对每个整数 $n \geqslant 0$，元素的序列

$$
d _ {m} = \mathrm{S} _ {m} (a _ {- n - m},..., a _ {- n - 1}, a _ {- n}; b _ {- n - m},..., b _ {- n - 1}, b _ {- n})
$$

在 A 中是平稳的。

**(ii)** 对每个整数 $n \geqslant 0$，令 $c_{-n}$ 为前一序列的极限。则元素 $c = (c_i)_{i \in I}$ 属于 CW(A, $\mathfrak{n}$, r)。我们令 $a + b = c$。

**(iii)** 上述加法规则给 CW(A) 赋以一个交换群结构，且与其拓扑相容。对 A 的每个幂零理想 $\mathfrak{n}$ 与每个整数 $r \geqslant 0$，CW(A) 的子集 CW(A, $\mathfrak{n}$, r) 是它的一个拓扑子群。对 CW $^{u}$ (A) 亦然。

**d)** 设 A、B 是两个环，$\varphi$ 是从 A 到 B 的环同态。以 CW( $\varphi$ ) 表示从 CW(A) 到 CW(B) 的、把 $(a_i)_{i\in I}$ 映为 $(\varphi(a_i))_{i\in I}$ 的映射。则 CW( $\varphi$ ) 是群同态且是连续映射。

## 解答

按题中公式取索引 $I=\{0,-1,-2,\ldots\}$，并可把 a) 的整数放宽为非负（要求 $\omega_0>0$）。

**a)** 对 $0\le i\le t$，令
$$
c_i=p^{-i-1}\sum_{j=0}^i p^j\omega_j .
$$
由总和的整除性，每个 $c_i$ 为整数，且因 $\omega_0>0$ 而至少为一。又 $\omega_i=pc_i-c_{i-1}$，其中 $c_{-1}=0$。于是 $\sum_i\omega_i=pc_t+(p-1)\sum_{i<t}c_i\ge p+t(p-1)$，也适用于 $t=0$。

**b)** 令最左两个变量为零即从 $S_{m+1}$ 得 $S_m$（位移保加法）。所以差的每个单项式都含最左端变量，且由加法的权齐次性有 $\sum_{i=0}^{m+1}p^i\omega_i=p^{m+1}$。落在 $\eta_r$ 中的变量恰是 $0\le i\le t=m+1-r$ 的各对。其加权部分被 $p^{t+1}$ 整除，故由 a) 这些变量的总次数至少为 $p+(m+1-r)(p-1)$。当 $m$ 满足所列界时，该数至少为 $s$，故差在 $\eta_r^s$ 中。

**c)(i)、(ii)** 若 $\mathfrak n^s=0$，将 b) 应用到坐标从 $-n$ 倒数的窗口，因尾项于该窗口的指标 $r$ 以后落在 $\mathfrak n$，得与输入无关的稳定窗口上界。若 $n\ge r$，用于计算 $c_{-n}$ 的所有坐标都在 $\mathfrak n$，又 $S_m$ 无常数项，故输出仍在 $\mathfrak n$。

**(iii)** 各阶段 $CW(A,\mathfrak n,r)$ 上加法连续，因为每个输出只用有限窗口。Witt 取负的普遍整系数多项式同样是权齐次的，且与补零相容；原样应用 b) 的单项式证明，给取负的稳定窗口、保持阶段及连续性。于是各阶段中，有限支撑元稠密，三个输入的加法或两个输入互为逆的等式，都可对任一固定输出坐标先截成足够长的有限向量，再用有限阶段的 Witt 等式。这就证明交换群公理。任意有限组输入同属一个阶段，因为有限个幂零理想之和仍幂零。整体的坐标映射连续，故 Hausdorff；有限支撑元在每个阶段稠密，故在整体稠密。

每个阶段的诱导拓扑是其原乘积拓扑，因为整体坐标都连续，且各阶段嵌入也连续。若按拓扑群范畴取归纳极限，则整体按定义为拓扑群，使用使各阶段嵌入连续的最细群拓扑。题面按拓扑空间取终拓扑时，加法可以不联合连续，反例如下。

取无限域 $k$ 及 $A=k[x_1,x_2,\ldots]/(x_i^2:i\ge1)$，令 $J_m=(x_1,\ldots,x_m)$。这些是幂零理想，且对所有幂零理想共尾。事实上，若 $\mathfrak n$ 不包含于任一 $J_m$，给一个由其元素相乘得到的非零有限变量多项式 $b$，取 $m$ 涵盖其变量，再取 $f\in\mathfrak n\setminus J_m$。把 $f$ 展开为新变量的无平方单项式，至少有一个系数在 $k[x_1,\ldots,x_m]/(x_i^2)$ 中常数项非零即为单位，故 $bf\ne0$。由此可造任意长度的非零积，与幂零矛盾。

对每个 $m\ge2$、$j>m+4$，令 $u_{m,j}$ 只在坐标 $-m$ 取 $\lambda_j x_1$，其中 $\lambda_j\in k$ 两两不同；令 $v_{m,j}$ 从坐标 $-j$ 开始的整个尾均为 $x_m$，此前为零。设 $Z$ 由所有 $u_{m,j}+v_{m,j}$ 组成。模 $J_{m-1}$，该和的尾一直为非零的 $x_m$，因此它不属于任何 $CW(A,J_n,r)$ 若 $n<m$。另一方面，两个输入的所有坐标落在三次幂为零的理想 $(x_1,x_m)$，由 b) 可用至多四个相继坐标计算其和在 $-m$ 的取值，故该坐标是 $\lambda_j x_1$。对固定 $m$，随 $j$ 变化所得和构成乘积拓扑中的闭离散集（在该坐标每个值最多对应一个元素）。每个阶段只与有限多个这样的集合相交，故 $Z$ 在终拓扑闭，且不含零。

对零的任意两个邻域 $U,V$，$U$ 在 $CW(A,J_1,1)$ 内含一个有限坐标的零邻域，故对充分大的 $m$，所有 $u_{m,j}$ 都属于 $U$。固定此 $m$ 后，$v_{m,j}\to0$ 于 $CW(A,J_m,1)$，故充分大的 $j$ 有 $v_{m,j}\in V$。于是 $U+V$ 总与 $Z$ 相交，不可能包含于零邻域 $CW(A)\setminus Z$。因此关于整体拓扑群的声称，在拓扑空间的归纳极限解释下需要修正。

**d)** 每个幂零理想 $\mathfrak n$ 的像生成 $B$ 的幂零理想 $\varphi(\mathfrak n)B$，故逐坐标映射把一个阶段连续送入相应阶段。稳定公式及多项式特化说明它保加法。由终拓扑的定义（或者拓扑群的归纳极限性质），整体连续。

---
