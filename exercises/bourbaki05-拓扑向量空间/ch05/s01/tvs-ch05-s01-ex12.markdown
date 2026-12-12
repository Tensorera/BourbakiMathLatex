## 题面

**a)** 证明：存在一个数 $c_{0} > 0$，使得对每个维数为 $n$ 的实赋范向量空间 E 以及每个整数 $k \leqslant c_{0} n$，存在 E 上的一个希尔伯特范数 $x \mapsto \| x \|_{2}$ 使得 $\| x \|_{2} \leqslant \| x \|$（对所有 $x \in \mathbf{E}$），以及一个标准正交系 $(x_{j})_{1 \leqslant j \leqslant k}$（由 E 的 $k$ 个元素组成，关于该希尔伯特结构），其范数满足 $\| x_{j} \| \leqslant 2$。（利用 V, p. 60 的习题 3。）b) 设 $n, m$ 是两个整数 $> 0$，满足 $n \leqslant c_{0} m$。设 E 是维数为 $m$ 的实赋范向量空间。证明：存在 E 的一个维数为 $n$ 的向量子空间 F、F 上的一个正且非退化的对称双线性型 $(x, y) \mapsto \langle x | y \rangle$，以及 F 的一个标准正交基 $\{a_{1}, a_{2}, ..., a_{n}\}$，使得

$$
\frac {1}{2} \sup _ {j} | \langle a _ {j} | x \rangle | \leqslant \| x \| \leqslant \| x \| _ {2}
$$

（其中 $\| x\| _2^2 = \langle x|x\rangle$）对所有 $x\in \mathrm{F}$。（把 a) 应用于 E 的对偶 E'。）

## 解答

**a)** 先以习题 3 的最小外接椭球给出 Euclid 范数 $|\cdot|$，所以 $|x|\le\|x\|$。下面从其接触点选出条件良好的线性无关族。设 $C=\{v:\|v\|=|v|=1\}$。矩阵 $I/n$ 在 $\operatorname{conv}\{vv^{\mathsf t}:v\in C\}$ 中。否则对这个紧凸集作严格分离，减去适当的标量矩阵后会得到对称矩阵 $B$，其迹正而 $v^{\mathsf t}Bv<0$（$v\in C$）。在单位球与接触点邻近的部分，扰动 $|x|^2+s x^{\mathsf t}Bx$ 不增；其余部分由紧性有严格余量。故充分小的 $s>0$ 仍给外接椭球，而行列式增加（导数为 $\operatorname{tr} B$），矛盾。于是有 $I=\sum_j c_j v_jv_j^{\mathsf t}$，$c_j>0,\sum_j c_j=n$。

采用 Spielman–Srivastava 的受限可逆性定理 2。把各 $v_j$ 重复适当的整数次，使所得 $m$ 列 $w_i$ 的重复频率充分近似 $c_j/n$，其框架算子 $S=\sum_i w_iw_i^{\mathsf t}$ 满足 $\|S\|_{\mathrm{op}}\le2m/n$ 且正定。把定理用于单位分解 $\sum_i(S^{-1/2}w_i)(S^{-1/2}w_i)^{\mathsf t}=I$，线性算子取 $S^{1/2}$、参数取 $1/4$。其平方 Hilbert–Schmidt 范数为 $m$，稳定秩至少 $n/2$，所以能选出至少 $\lfloor n/32\rfloor$ 列，使它们的合成映射 $W$ 满足 $|Wz|\ge(3/4)\|z\|_2$。需要的 $k$ 列可从中截取，仍保持此估计。以这些列的张成空间和其 Euclid 正交补分解 $E$。在前者规定新 Hilbert 范数 $|Wz|_{\mathrm{new}}=(3/4)\|z\|_2$，在后者取原 Euclid 范数，并取正交和，则 $|\cdot|_{\mathrm{new}}\le|\cdot|\le\|\cdot\|$。取 $x_j=(4/3)w_j$ 即得标准正交系，甚至有 $\|x_j\|\le4/3$。可取 $c_0=1/32$。[Spielman–Srivastava 原论文](https://arxiv.org/abs/0911.1114)

**b)** 在 $E'$ 用 a)，再把所得 Hilbert 范数对偶化到 $E$。由于 $|\cdot|'_2\le\|\cdot\|'$，对偶范数满足 $\|\cdot\|\le|\cdot|_2$。把所选正交单位列对应成 $E$ 的 Hilbert 空间向量 $a_j$，令 $F$ 为其张成；其坐标线性型在 $E'$ 的原范数至多 $2$，故 $|\langle a_j,x\rangle|\le2\|x\|$。用 a) 的较强常数还能将 $2$ 改为 $4/3$。

---
