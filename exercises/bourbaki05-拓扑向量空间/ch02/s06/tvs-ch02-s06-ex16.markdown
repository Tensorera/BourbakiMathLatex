## 题面

设 $\mathbf{F}$ 是直线的乘积，$\mathbf{C}$ 是 $\mathbf{F}$ 中的一个闭凸集。

**a)** 证明：存在 $x_0 \in \mathbf{F}$ 、两个集合 I 与 J，以及一个拓扑同构 $u$ （从 $\mathbf{F}$ 到 $\mathbf{R}^{\mathbf{I}} \times \mathbf{R}^{\mathbf{J}}$ 上的），使得 $u(x_0 + \mathbf{C})$ 形如 $\mathbf{R}^{\mathbf{I}} \times \mathbf{A}$ ，其中 $\mathbf{A}$ 是 $\mathbf{R}_+^{\mathbf{J}}$ 中的一个闭凸集。（注意我们有 $\mathbf{F} = \mathbf{G}^*$ ，这里 $\mathbf{F}$ 带拓扑 $\sigma(\mathbf{G}^*, \mathbf{G})$ ；考察极集 $C^\circ$ （$C$ 在 $G$ 中的极集）、$G$ 中由 $C^\circ$ 生成的向量子空间，以及该子空间的一个补。）

**b)** 如果 C 不含任何仿射直线，那么 $(x, y) \mapsto x + y$ （从 $C \times C$ 到 $F$ 的映射）是真映射。

**c)** 假设 C 是以 0 为顶点的锥，且由 F 的一致结构在 C 上诱导的一致结构是可度量化的。那么，如果集合 I 与 J、点 $x_0$ 和映射 $u$ 满足 $a$ ) 的条件，则 I 是可数的，且存在 J 的一个可数子集 H，使得典范投影 $p: \mathbf{R}^{\mathrm{I}} \times \mathbf{R}^{\mathrm{J}} \to \mathbf{R}^{\mathrm{I}} \times \mathbf{R}^{\mathrm{H}}$ 到 $u(x_0 + \mathbf{C})$ 上的限制是一致子空间 $u(x_0 + \mathbf{C})$ （$\mathbf{R}^{\mathrm{I}} \times \mathbf{R}^{\mathrm{J}}$ 中的一致子空间）到一致子空间 $p(u(x_0 + \mathbf{C}))$ （$\mathbf{R}^{\mathrm{I}} \times \mathbf{R}^{\mathrm{H}}$ 中的一致子空间）上的同构。

## 解答

**a)** 写 $F=G^*$ 带逐点评价拓扑，设 $C$ 非空。令
$$
D=\{g\in G:\inf_{x\in C}\langle x,g\rangle>-\infty\},\qquad L=\operatorname{span}D.
$$
由分离，$C$ 是这些带有限下界的闭半空间的交，故沿 $L^\perp$ 平移不变。取 $L$ 的一组从 $D$ 中选出的 Hamel 基 $(g_j)_{j\in J}$，并添一组补基 $(g_i)_{i\in I}$ 成为 $G$ 的基。以横跨两组基的评价为坐标得到 $u:F\to\mathbf R^I\times\mathbf R^J$ 的拓扑同构。规定 $x_0(g_j)=-\inf_C g_j$，其余坐标任取，就有 $u(x_0+C)$ 的 $J$ 坐标非负。沿 $L^\perp$ 的不变性使 $I$ 坐标任意，得到 $\mathbf R^I\times A$，其中 $A$ 闭且凸（用 $I$ 坐标为零的闭截面）。若 $C=\varnothing$，取 $A=\varnothing$ 即可。

**b)** 若 $C$ 不含直线且非空，a) 中 $I$ 必为空。平移及线性变换后可令 $C\subset\mathbf R_+^J$。若 $K$ 是目标中的紧集，则 $x+y\in K$ 迫使每个非负坐标 $x_j,y_j$ 都小于等于 $\sup_{z\in K}z_j$。故逆像在乘积紧盒中闭而紧。它也在任意基变换下是闭映射：若一个闭集中的网 $(x_i,y_i,w_i)$ 满足 $(x_i+y_i,w_i)\to(z,w)$，在紧空间 $[0,\infty]^{J}\times[0,\infty]^J$ 中取 $(x_i,y_i)$ 的收敛子网。由于每个和坐标趋于有限值，所有极限坐标有限。于是两极限属于 $C$，且其和为 $z$，连同 $w_i\to w$，闭性给出所需原像。因此加法是题意的真映射。此论证也适用于固定有限多个因子的加法，值域相应平移。

**c)** 对 $u(x_0+C)$ 的可度量一致结构取可数基本一致邻域。对其中每个，取一个由有限多个积坐标控制的基本一致邻域，其限制包含于它。所有选择的坐标并成可数集 $K$；这些坐标已诱导原来的整个一致结构，且因后者 Hausdorff 也分离点。$A$ 非空（$C$ 含零），若某个 $i\in I$ 不在 $K$，可保持 $A$ 点和其余坐标不动，只改这个 $I$ 坐标，得到不被 $K$ 分离的两点。这不可能，故 $I\subset K$ 并可数。取 $H=J\cap K$，投影保留的坐标正好诱导相同一致结构且映射单射，故为到像的一致同构。

---
