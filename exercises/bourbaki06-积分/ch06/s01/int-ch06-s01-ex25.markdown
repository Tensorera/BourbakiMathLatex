## 题面

设 F 是可分 Fréchet 空间，其中每个对 $\sigma(F, F')$ 的 Cauchy 序列都对这一拓扑收敛（例如空间 $L^1(T', \nu)$，其中 $T'$ 具有可数基（第 V 章 §5，习题 16 b）））。试证 T 到 F 中的每个标量本质可积映射 f 都是标量良可积的。（先证明对每个具有紧支集的函数 $g \in \mathcal{L}^\infty(\mu)$，有 $\int g\mathbf{f} d\mu \in F$，这要注意到 f 是 $\mu$-可测的（第 5 号，命题 12），并应用第 2 号的命题 8 与假设。然后借助假设由此推出：$\int_A g\mathbf{f} d\mu \in F$ 对每个函数 $g \in \mathcal{L}^\infty$ 以及每个为可数个紧集之并的集 A 都成立。最后，用习题 19 的记号，证明在 $u_{\mathbf{f}}$ 之下，$F'$ 的每个等度连续子集的像都在 $L^1$ 中相对弱紧，这里要用 Eberlein 定理（TVS，IV，§5，第 3 号，定理 1）以及 $F'$ 的等度连续子集对 $\sigma(F', F)$ 可度量化这一事实。）

## 解答

由命题 12，$f$ 在原拓扑可测。在任一紧集 $K$ 内，可取递增紧集 $K_n$，其上 $f$ 连续，且 $\mu(K\setminus K_n)\to0$。对任一有界可测 $g$，在 $K_n$ 上用命题 8：$f(K_n)$ 的闭绝对凸包在 Fréchet 空间中有界完备，对 $g$ 的正负部分分别用有限测度 $|g|\mu$，便有 $\int_{K_n}gf\in F$。这些积分逐标量收敛，故弱序列完备性给出 $\int_Kgf\in F$。再用有限并组成的递增紧覆盖，同理可把 $K$ 换成任一可数紧集并 $A$。

取弱星紧极集 $B'\subset F'$，它因 $F$ 可分而弱星可度量。给定 $z_n'\to z'$ 在其中的一列，选一个可数紧集并 $A$，同时承载所有 $u_f(z_n')$ 与 $u_f(z')$ 的 $L^1$ 质量（每个类可由紧支集函数在 $L^1$ 中逼近）。则对每个 $g\in L^\infty$，
$$
\int_T g\langle f,z_n'\rangle=\Big\langle \int_A gf,z_n'\Big\rangle\longrightarrow
\Big\langle \int_A gf,z'\Big\rangle=\int_T g\langle f,z'\rangle .
$$
所以 $I(g)$ 在每个 $B'$ 上弱星连续；由 $F$ 完备及上一题所用的对偶判据，$I(g)\in F$。这正是标量良可积性。

---
