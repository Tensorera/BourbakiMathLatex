## 题面

**第 7 题**

设 A 为极大理想为 m 的局部环，M 为有限生成 A-模，$(x_{1}, \ldots, x_{d})$ 为 m 中元素组成的、对 A-模 M 相交的序列，x 为理想 $x_{1}A + \cdots + x_{d}A$。

**a)** 假设 A-模 M 是忠实的。则 $\mathrm{gr}_{x}(\mathbf{A})$ 除以其幂零根基 n 所得的商同构于 $(\mathbf{A}/\mathfrak{m})[\mathbf{X}_{1}, \ldots, \mathbf{X}_{d}]$，且 $(\mathrm{gr}_{x}(\mathbf{M}))_{n}$ 是一个 $(\mathrm{gr}_{x}(\mathbf{A}))_{n}$-模，有限长度为 $e_{x}(\mathbf{M})$。

**b)** 一般情形下，$\mathrm{gr}_{x}(\mathbf{A})$ 有唯一的极小素理想 n，且 $(\mathrm{gr}_{x}(\mathbf{M}))_{n}$ 是一个 $\mathrm{gr}_{x}(\mathbf{A})$-模，有限长度为 $e_{x}(\mathbf{M})$。

## 解答

这里因为要用 $e_{\mathbf x}(M)$，先取 $\mathbf x$ 为 $M$ 的参数理想，即 $\ell(M/\mathbf xM)<\infty$，$d=\dim_A M$；否则这个有限余长度的重数一般未定义。

**a)** $M$ 忠实时 $\dim A=d$，由 Nakayama 在各素点处看支撑，$\mathbf x$ 为 $\mathfrak m$-准素。令 $G=\operatorname{gr}_{\mathbf x}A$，其零次环为 Artin 局部 $A/\mathbf x$。$\mathfrak m G$（即 $(\mathfrak m/\mathbf x)G$）幂零，且 $G/\mathfrak mG$ 是由 $d$ 个一次元生成的 $k$-代数，维数为 $\dim G=d$。因此从 $k[X_1,\ldots,X_d]$ 到此商的满射没有核（非零理想将降维），商是整环，$\mathfrak n=\mathfrak mG$ 正是唯一极小素及幂零根。

令 $N=\operatorname{gr}_{\mathbf x}M$。题中下标 $\mathfrak n$ 表示在素点局部化。作有限分次素过滤，只有维数 $d$ 的商对最高 Hilbert 系数有贡献，且因 $G/\mathfrak n$ 是标准多项式环，每个等于 $1$（移位不改）。这些商恰是在 $\mathfrak n$ 处局部化后留下的组成因子，每个长度 $1$。所以 $e_{\mathbf x}(M)=\ell_{G_{\mathfrak n}}N_{\mathfrak n}$。

**b)** 一般应在 $A'=A/\operatorname{Ann}_A M$ 的相伴分次环 $G'$ 上使用 a)。$G\twoheadrightarrow G'$，$N$ 为其模，唯一泛素从 $G'$ 拉回到 $N$ 在 $G$ 上支撑的唯一极小素；局部化长度在该商映射下不变，仍等于重数。原来 $G$ 的全谱未必只有一个极小素。例如 $A=k[[u,v,w]]/(uv)$，$M=A/(u,v)$，$\mathbf x=(w)$ 是 $M$ 的参数理想，但 $G=(k[[u,v]]/(uv))[W]$ 有两个极小素。

---
