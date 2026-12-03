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

---
