## 题面

**第 7 题**

设 I 为含有可数共尾子集的定向集，A 为一个环（不必交换）。我们拟证明，以 I 为指标的投射（左）A-模的每个归纳极限的投射维数都 $\leqslant 1$（A, X, p.~134）。

**a)** 设 $((\mathbf{Q}_i)_{i\in \mathbf{I}},(\varphi_{i,j})_{i < j})$ 为投射 A-模的归纳系统，且 $Q = \varinjlim_{I} Q_i$。为证明 $Q$ 的投射维数 $\leqslant 1$，归约到 $I = \mathbf{N}$ 的情形。此时有正合序列

$$
0 \longrightarrow \bigoplus_ {n \in \mathbf {N}} Q _ {n} \stackrel {u} {\longrightarrow} \bigoplus_ {n \in \mathbf {N}} Q _ {n} \longrightarrow Q \longrightarrow 0
$$

其中对于每个 $n \in \mathbf{N}$ 及每个 $x \in \mathbf{Q}_n$，有

$$
u (x) = \varphi_ {n, n + 1} (x) - x.
$$

**b)** 设 $((\mathbf{P}_i)_{i\in I}, (\varphi_{i,j})_{i < j})$ 为投射 A-模的归纳系统，使得对于每个对 $(i,j)$（其中 $i < j$），$\varphi_{i,j}$ 都是单射，且模 $\operatorname{Coker}(\varphi_{i,j})$ 是投射的。证明模 $\mathbf{P} = \varinjlim_{I} \mathbf{P}_i$ 是投射的。（设 $0 \to \mathbf{M}' \to \mathbf{M} \to \mathbf{M}'' \to 0$ 是 A-模的正合序列。则

$$
0 \to \operatorname{Hom} _ {\mathbf {A}} (\mathrm{P} _ {i}, \mathrm{M} ^ {\prime}) \to \operatorname{Hom} _ {\mathbf {A}} (\mathrm{P} _ {i}, \mathrm{M}) \to \operatorname{Hom} _ {\mathbf {A}} (\mathrm{P} _ {i}, \mathrm{M} ^ {\prime \prime}) \to 0
$$

这是交换群的射影系统的正合序列，且射影系统 $i \mapsto \mathrm{Hom}_{\mathbf{A}}(\mathbf{P}_{i}, \mathbf{M}')$ 对离散拓扑具有 Mittag-Leffler 性质（TG, II, p.18）。由此可推出射影极限序列是正合的。）

**c)** 设 $(\mathbf{Q}_i)_{i\in I}$ 为投射 A-模的归纳系统。对于每个 $i\in \mathbf{I}$，令 $\mathbf{R}_i = \bigoplus_{j\leqslant i}\mathbf{Q}_j$，并且对于 $i < i'$，令 $\psi_{i,i'}: \mathbf{R}_i \to \mathbf{R}_{i'}$ 为典范单射。定义归纳系统的正合序列 $0 \to (\mathbf{P}_i) \to (\mathbf{R}_i) \to (\mathbf{Q}_i) \to 0$，使得 $(\mathbf{P}_i)$ 满足 $b$ 的假设。由此推出 $a$ 的另一种证明。）

## 解答

**(a)** 从可数共尾子集中逐次选择共同上界，得到递增的共尾序列，故可把指标集换为 $\mathbf N$。设 $D=\bigoplus_n Q_n$，$u$ 将第 $n$ 项的 $x$ 送到第 $n+1$ 项的 $\varphi_{n,n+1}(x)$ 减去第 $n$ 项的 $x$。若一个非零有限支集元素的最早非零分量在第 $n$ 项，则它的像在第 $n$ 项恰是该分量的负数，故 $u$ 单射。$D/\operatorname{Im}u$ 的关系恰将相邻阶段的元素相识别，满足归纳极限的泛性质。于是有题给的短正合列，两项 $D$ 都投射，故极限投射维数至多一。

**(b)** 同样换成递增共尾序列。每个过渡映射单射、余核投射，故分裂。选补模 $C_n$，则极限同构于 $P_0\oplus\bigoplus_{n\ge0}C_n$，为投射模。等价地，限制映射 $\operatorname{Hom}(P_{n+1},N)\to\operatorname{Hom}(P_n,N)$ 对任一 $N$ 都满射，因此题中逆系统满足所需的 Mittag-Leffler 条件。

**(c)** 定义 $\epsilon_i:R_i=\bigoplus_{j\le i}Q_j\to Q_i$，第 $j$ 项作用为 $\varphi_{ji}$。它由第 $i$ 项的包含分裂，并与过渡映射相容。令 $P_i=\ker\epsilon_i$，得所需正合归纳系统，且 $P_i$ 投射。若 $i<i'$，把 $P_{i'}$ 识别成 $\bigoplus_{j\le i',\,j\ne i'}Q_j$：给定其余坐标，由 $\epsilon_{i'}=0$ 唯一确定第 $i'$ 个坐标。在此识别下 $P_i\to P_{i'}$ 是 $P_i\subset R_i\subseteq\bigoplus_{j\le i',j\ne i'}Q_j$。两处包含都分裂，余核由 $Q_i$ 和新增坐标的投射模直和组成，故投射。由 (b)，$\varinjlim P_i$ 投射；$\varinjlim R_i=\bigoplus_{j\in I}Q_j$ 也投射。取正合归纳极限，再得 $Q$ 的长一投射分解。

---
