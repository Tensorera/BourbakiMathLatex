## 题面

¶ 设 K 为一个无限交换域，m、n、r 为三个整数 $\geqslant0$ ，使得 $r\leqslant n\leqslant m$ ；设 $\mathbf{M}_{m,n}(\mathbf{K})$ 为由 K 上类型为 $(m,n)$ 的矩阵组成的（mn 维）K-向量空间，而 V 为 $\mathbf{M}_{m,n}(\mathbf{K})$ 的一个向量子空间，使得 r 是矩阵 $X\in V$ 的秩的最大值。我们打算证明不等式

$$
\dim (\mathbf {V}) \leqslant m r.\tag{*}
$$

(a) 证明我们可以假设 $m = n$ 且矩阵

$$
X _ {0} = \left( \begin{array}{c c} I _ {r} & 0 \\ 0 & 0 \end{array} \right)
$$

属于 V。由此推出每个矩阵 $X \in \mathbf{V}$ 都具有形式

$$
\left( \begin{array}{c c} X _ {1 1} & X _ {1 2} \\ X _ {2 1} & 0 \end{array} \right)
$$

（其中 $X_{11}$ 的阶为 $r$ ）且满足条件 $X_{21}X_{12} = 0$ （利用如下事实：对所有 $\xi \in \mathbf{K}$ ，矩阵 $\xi X_0 + X$ 的秩 $\leqslant r$ ）。

(b) 从 (a) 推出，对于两个矩阵 $X$ , $Y$ （属于 $\mathbf{V}$ ），

$$
X _ {2 1} Y _ {1 2} + Y _ {2 1} X _ {1 2} = 0.
$$

(c) 对每个矩阵 $X \in \mathbf{V}$ ，我们记 $F(X) = (X_{11}X_{12}) \in \mathbf{M}_{r,n}(\mathbf{K})$ ；$f$ 是一个线性映射，且 $\dim(\mathbf{V}) = \dim(\operatorname{Im}(f)) + \dim(\operatorname{Ker}(f))$ 。另一方面，设 $u_x$ 表示线性形式 $(\mathrm{Y}_{11}\mathrm{Y}_{12}) \mapsto \operatorname{Tr}(\mathrm{X}_{21}\mathrm{Y}_{12})$ （定义在 $\mathbf{M}_{r,n}(\mathbf{K})$ 上）。证明线性映射 $X \mapsto u_X$ （从 $\operatorname{Ker}(f)$ 到对偶 $(\mathbf{M}_{r,n}(\mathbf{K}))^*$ 中）是单射；并通过注意在 $X \mapsto u_X$ 下 $\operatorname{Ker}(f)$ 的像包含于 $\operatorname{Im}(f)$ 的正交补中来完成 (\*) 的证明。

## 解答

**(a)** 可补零列至 $m\times m$，不改变维数和秩上界，故化为 $m=n$。选一个秩 $r$ 的矩阵，以可逆行列变换将其化为 $X_0$，同时变换整个 $V$。$r=0$ 或 $r=n$ 时所求上界直接成立。其他情形，固定右下块的一个位置，把它所在行、列与左上全部 $r$ 行列合在一起。$\xi X_0+X$ 的这一个 $r+1$ 阶子式对所有 $\xi\in K$ 为零，故作为多项式为零。其 $\xi^r$ 系数就是 $X_{22}$ 的相应项，于是 $X_{22}=0$。在此条件下，$\xi^{r-1}$ 系数为 $-(X_{21}X_{12})$ 的相应项：至少一个左上位置要用于从增添行、列进出，其余 $r-1$ 个位置取对角 $\xi$。因此 $X_{21}X_{12}=0$。

**(b)** 将 (a) 的乘积式对 $X+Y$ 展开，消去两个各自为零的平方项，得到交叉项等式。

**(c)** 令 $f$ 取前 $r$ 行，值在维数为 $rn$ 的 $M_{r,n}(K)$ 中。对 $\ker f$，唯一可能的非零块为 $X_{21}$。矩形矩阵间的配对 $(X_{21},Y_{12})\mapsto\operatorname{Tr}(X_{21}Y_{12})$ 非退化，因为取矩阵单位可读出任一系数。故 $X\mapsto u_X$ 单射。取 $Y\in V$，由 (b) 及 $X_{12}=0$，有 $X_{21}Y_{12}=0$，故像在 $\operatorname{im}f$ 的零化子中。由秩零化度公式，
$$
\dim V=\dim\operatorname{im}f+\dim\ker f
\le\dim\operatorname{im}f+(rn-\dim\operatorname{im}f)=rn.
$$
在补列后的方阵中 $n=m$，即得到原题的 $mr$。

---
