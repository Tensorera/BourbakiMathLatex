## 题面

¶ 采用习题 8 的假设与记号。用 $f': \mathrm{D} \to \mathrm{B}$ 与 $g': \mathrm{D} \to \mathrm{A}$ 表示由两个投射导出的同态，并用

$$
\varphi_ {1}: \mathrm{K} _ {1} (\mathrm{D}) \rightarrow \mathrm{K} _ {1} (\mathrm{A}) \times \mathrm{K} _ {1} (\mathrm{B}) \quad \text { and } \quad \psi_ {1}: \mathrm{K} _ {1} (\mathrm{A}) \times \mathrm{K} _ {1} (\mathrm{B}) \rightarrow \mathrm{K} _ {1} (\mathrm{C})
$$

表示由 $\varphi_1(z) = (g'^* (z), f'^* (z))$ 与 $\psi_1(x,y) = f^* (x) - g^* (y)$ 定义的映射。

a) 证明序列

$$
\mathrm{K} _ {1} (\mathrm{D}) \xrightarrow {\varphi_ {1}} \mathrm{K} _ {1} (\mathrm{A}) \times \mathrm{K} _ {1} (\mathrm{B}) \xrightarrow {\psi_ {1}} \mathrm{K} _ {1} (\mathrm{C})
$$

是正合的（注意 $f(\mathrm{E}(\mathrm{A})) = \mathrm{E}(\mathrm{C})$）。证明若此外还存在一个环同态 $s : C \to A$ 使得 $f \circ s = Id_{C}$，则 $\psi_{1}$ 是满射。

b) 对每个整数 n 与 $\mathbf{GL}_{n}(\mathrm{C})$ 的每个元素 g，用 $P_{g}$ 表示与模 $A^{n}$、$B^{n}$ 以及从 $C \otimes_{A} A^{n}$ 到 $C \otimes_{B} B^{n}$ 的以 g 为矩阵的同构相伴的投射 D-模（习题 8）。构造一个同态 $\partial : K_{1}(\mathrm{C}) \to K_{0}(\mathrm{D})$，使得 $\partial \circ \iota_{n}(g) = [\mathrm{P}_{g}] - [\mathrm{D}_{s}^{n}]$ 对每个整数 n 与 $\mathbf{GL}_{n}(\mathrm{C})$ 的每个元素 g 成立。

c) 证明序列

$$
\mathrm{K} _ {1} (\mathrm{D}) \xrightarrow {\varphi_ {1}} \mathrm{K} _ {1} (\mathrm{A}) \times \mathrm{K} _ {1} (\mathrm{B}) \xrightarrow {\psi_ {1}} \mathrm{K} _ {1} (\mathrm{C}) \xrightarrow {\partial} \mathrm{K} _ {0} (\mathrm{D}) \xrightarrow {\varphi_ {0}} \mathrm{K} _ {0} (\mathrm{A}) \times \mathrm{K} _ {0} (\mathrm{B}) \xrightarrow {\psi_ {0}} \mathrm{K} _ {0} (\mathrm{C})
$$

是正合的。

## 解答

**(a)** 由交换拉回图，$\psi_1\varphi_1=0$。反之，设 $x,y$ 分别由可逆矩阵 $X,Y$ 表示，且 $f^*x=g^*y$。稳定到同一个大小后，$f(X)g(Y)^{-1}$ 是初等矩阵的有限积。因为 $f$ 满射，每个初等矩阵都可提升到 $A$，所以可将 $X$ 左乘一个提升的初等乘积，使 $f(X)=g(Y)$，而其 $K_1$ 类不变。于是 $(X,Y)$ 逐项构成 $D$ 上的可逆矩阵，逆也逐项配对，它的类映到 $(x,y)$。这就得到了正合性。若 $f$ 有截面 $s$，则 $\psi_1(s^*z,0)=z$，所以满射。

**(b)** 记 $\delta_n(g)=[P_g]-[D^n]$。添加单位块使 $P_g$ 添加一个自由 $D$ 模，故 $\delta_n$ 与稳定相容。更换 $A^n$ 或 $B^n$ 的基，只会将拼接三元组替换为同构三元组，因此不会改变 $\delta_n$。特别地，用来自 $f(\operatorname{GL}(A))$ 的矩阵改变源基、用来自 $g(\operatorname{GL}(B))$ 的矩阵改变目标基都不改变它。$f(E(A))=E(C)$，所以在稳定后，乘以任何初等乘积也不改变它。故 $\delta_n$ 给出了一个定义在 $K_1(C)$ 上的函数 $\partial$。

两个拼接三元组的直和对应块对角矩阵，所以 $\delta(\operatorname{diag}(X,Y))=\delta(X)+\delta(Y)$。在 $K_1(C)$ 中，$\operatorname{diag}(X,Y)$ 的稳定类等于 $XY$ 的稳定类：将两个块分别写成稳定嵌入并用置换矩阵共轭其中一个即可。由已证的稳定类不变性，$\partial$ 是群同态，且满足题述公式。

**(c)** (a) 及第 8 题 (g) 已经给出两端的正合性。对 $K_1(C)$，来自 $A$ 或 $B$ 上可逆矩阵的过渡同构只改变一侧基，拼接模是自由的，因而 $\partial\psi_1=0$。反之，若 $\partial([X])=0$，则 $[P_X]=[D^n]$。取稳定同构中共同添加的有限投射模的补模，可得到 $P_X\oplus D^m\simeq D^{n+m}$。第 8 题 (e)、(f) 使该同构在两侧给出可逆基变换，使过渡矩阵 $\operatorname{diag}(X,I_m)$ 变为恒等矩阵。故在 $K_1(C)$ 中，$[X]$ 是来自 $A$ 和 $B$ 两个类的差（如取到相反号，可把两个类同时取负），即属于 $\operatorname{im}\psi_1$。

对 $K_0(D)$，由第 8 题 (e)，$P_X$ 的两侧基变换都自由，故 $\varphi_0\partial=0$。若 $z\in\ker\varphi_0$，给表示为虚差的被减模加一个投射补模，可写 $z=[P]-[D^n]$。$P$ 的两侧基变换分别与 $A^n,B^n$ 有相同的 $K_0$ 类，因此同时添加足够大的有限自由模后，确同构于相同秩的两侧自由模。取这个添加发生在 $D$ 上，则由第 8 题 (f)，所得 $P\oplus D^m$ 是某个 $X\in\operatorname{GL}_{n+m}(C)$ 的拼接模。因此 $z=\partial([X])$，证明了全序列各中间项的正合性。

---
