## 题面

**a)** 设 E、F 是两个 Fréchet 空间，G 是一个 Hausdorff 局部凸空间，$E'$ ，$F'$ ，$G'$ 分别是 E、F、G 的对偶。设 u 是从 $E' \times F'$ 到 $G'$ 中的一个双线性映射，当 $E'$ ，$F'$ ，$G'$ 分别带上弱拓扑 $\sigma(E', E)$ ，$\sigma(F', F)$ 与 $\sigma(G', G)$ 时，u 是分别连续的 (III, 第 28 页) 。证明：在这些条件下，u 是从 $E' \times F'$ 到 $G'$ 中的一个连续映射（当 $E'$ ，$F'$ 与 $G'$ 带上强拓扑时）。（对 $z \in G$ ，令 $\langle z, u(x', y') \rangle = \langle v_z(x'), y' \rangle$ ，其中 $v_z(x') \in F$ 。首先证明：若 $E'$ 带上强拓扑而 $F$ 带上初始拓扑，则诸 $v_z$ （当 $z$ 取遍一个有界集 $C$ （$G$ 中的）时）所成的集是等度连续的；为此利用 IV, 第 51 页, exerc. 19, d)。其次证明：存在 0 的一个邻域 $V'$ （对于 $E'$ 的强拓扑），使得诸集 $v_z(V')$ （当 $z$ 取遍 $C$ 时）的并在 $F$ 中是有界的；为此利用 III, 第 47 页, exerc. 5。）

**b)** 给出一个例子，以说明若假设 E 是 Fréchet 空间而 F 是 Fréchet 空间的一个严格归纳极限 (III, 第 47 页, exerc. 3)，则 a) 的结论不成立。

## 解答

**(a)** 固定 $G$ 中的有界集 $C$，设 $v_z:E'\to F$、$w_z:F'\to E$ 是两种转置，满足 $y'(v_zx')=x'(w_zy')=\langle z,u(x',y')\rangle$。它们存在是因为分别弱连续。

对每个 $x'$，$\{v_zx':z\in C\}$ 在 $F$ 中弱有界，因 $u(x',y')$ 对每个 $y'$ 都是 $G$ 的连续线性型，故在 $C$ 上有界。于是该族原拓扑有界。若 $V$ 是 $F$ 的闭绝对凸零邻域，则
$$
B_V=\{w_z y':z\in C,\ y'\in V^\circ\}
$$
在 $E$ 上弱有界：给定 $x'$，其上界就是 $\sup_{z\in C}p_V(v_zx')<\infty$。所以 $B_V$ 在 $E$ 有界，并且 $\sup_{z\in C}p_V(v_zx')=p_{B_V}(x')$。这给所需等度连续性。

取 $F$ 的可数零邻域基 $V_n$。$E$ 可度量，故可取 $t_n>0$ 使 $\bigcup_n t_n B_{V_n}$ 有界，例如调整 $t_n$ 使得在 $E$ 的前 $n$ 个定义半范数下 $t_n B_{V_n}$ 都受 $1$ 控制。其极集 $W$ 是 $E'_b$ 的零邻域，满足 $\sup_{x'\in W,z\in C}p_{V_n}(v_zx')\le1/t_n$。故 $D=\bigcup_{z\in C}v_z(W)$ 在 $F$ 有界，$D^\circ$ 是 $F'_b$ 的零邻域。对 $W\times D^\circ$，有 $\sup_{z\in C}|\langle z,u(x',y')\rangle|\le1$，从而对每个强半范数都有联合连续性。线性缩放及双线性给各点连续。

**(b)** 取 $E=\mathbb R^{\mathbb N}$ 为积 Fréchet 空间，$F=\mathbb R^{(\mathbb N)}$ 为拓扑直和（有限维空间的严格归纳极限），$G=\mathbb R$。在 $E'=\mathbb R^{(\mathbb N)}$、$F'=\mathbb R^{\mathbb N}$ 上取 $u(x',y')=\sum_n x'_ny'_n$。它对相应弱拓扑分别连续，因为各单边求值由 $E$、$F$ 中一个向量给出。$F'_b$ 仍为乘积拓扑，因为 $F$ 的有界集只涉及有限坐标。故其任一零邻域都放过一个坐标的整条直线，而 $E'_b$ 的零邻域吸收该坐标的非零向量，$u$ 在这两个邻域的乘积上无界。因此不联合连续。

---
