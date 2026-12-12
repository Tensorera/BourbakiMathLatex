## 题面

**a)** 沿用习题 6 的记号，证明：为使 $\mathbf{M} + \mathbf{N}^{\circ}$ 是闭的，必要且充分的是 $\mathbf{M} + \mathbf{N}^{\circ} = (\mathbf{M}^{\circ} \cap \mathbf{N})^{\circ}$。

**b)** 证明下列性质等价：

$\alpha)$

$$
\varepsilon (\mathbf {M}, \mathbf {N}) <   1;
$$

β) $M + N^{\circ}$ 在 E 中是闭的；

$\gamma)$ 若 $\tilde{\mathbf{M}}$ 是 $\mathbf{M} \cap \mathbf{N}^{\circ}$ 在 $\mathbf{M}$ 中的正交补，而 $(\mathbf{N}^{\circ})^{\sim}$ 是 $\mathbf{M} \cap \mathbf{N}^{\circ}$ 在 $\mathbf{N}^{\circ}$ 中的正交补，则 $\mathbf{E}$ 是 $\mathbf{M}^{\circ} \cap \mathbf{N}$、$\mathbf{M} \cap \mathbf{N}^{\circ}$、$\tilde{\mathbf{M}}$ 与 $(\mathbf{N}^{\circ})^{\sim}$ 的直和。此外，若 $R$ 与 $S$ 分别是这一分解所对应的、从 $\mathbf{E}$ 到 $\mathbf{M}$ 与 $(\mathbf{N}^{\circ})^{\sim}$ 上的投影，则有 $\| R \| = \| S \| = (1 - \varepsilon^2 (\mathbf{M}, \mathbf{N}))^{1/2}$。（为看出 $\alpha$ ) 蕴涵 $\beta$ )，首先注意：若 $x \in \tilde{\mathbf{M}}$ 且 $y \in (\mathrm{N}^\circ)^{\sim}$，则 $|\langle x | y \rangle| \leqslant \varepsilon (\mathbf{M}, \mathbf{N}) \| x \| . \| y \|$；然后，设 $u = x + y + t$ 是一个元素 $u \in \mathbf{M} + \mathrm{N}^\circ$ 的分解，其中 $x \in \mathbf{M}$、$y \in (\mathrm{N}^\circ)^{\sim}$ 且 $t \in \mathbf{M} \cap \mathrm{N}^\circ$，由此推出 $\| x \| \leqslant (1 - \varepsilon^2 (\mathbf{M}, \mathbf{N}))^{-1/2} \| u \|, \| y \| \leqslant (1 - \varepsilon^2 (\mathbf{M}, \mathbf{N}))^{-1/2} \| u \|$ 以及 $\| t \| \leqslant \| u \|$。为证明 $\gamma$ ) 蕴涵 $\alpha$ )，考察分解 $v = v_1 + v_2$（对一个 $v \in \tilde{\mathbf{M}}$），其中 $v_1$ 是 $v$ 到 $\tilde{\mathbf{N}}$（即 $\mathbf{N} \cap \mathbf{M}^\circ$ 在 $\mathbf{N}$ 中的正交补）上的正交投影；我们有 $R.v_1 = v$，且假若有 $\varepsilon (\mathbf{M}, \mathbf{N}) = 1$，就会存在一个序列 $(v_n) \in \mathbf{M}$，使得 $\| v_n \| = 1$ 且使得 $\| (v_n)_1\|$ 趋于 0。其次证明限制 $R_1$（即 $R$ 到 $\tilde{\mathbf{N}}$ 上的限制）是从 $\tilde{\mathbf{N}}$ 到 $\tilde{\mathbf{M}}$ 上的一个双射；为计算 $\| R \|$，证明 $\| R_1^{-1} \| \leqslant (1 - \varepsilon^2 (\mathbf{M}, \mathbf{N}))^{1/2}$。

**c)** 由 b) 推出：若 $M + N^{\circ}$ 是闭的，则 $M^{\circ} + N$ 也是闭的。

## 解答

**a)** $(M+N^\perp)^\perp=M^\perp\cap N$，再取正交补就是前者闭包，立即得断言。

**b)** 置 $A=M\cap N^\perp$、$X=\widetilde M$、$Y=(N^\perp)^\sim$、$D=M^\perp\cap N$，以及 $\varepsilon=\varepsilon(M,N)$。$A,D$ 彼此及与 $X+Y$ 正交，$X\cap Y=0$，且
$$
\sup_{\|x\|=\|y\|=1,\ x\in X,y\in Y}|\langle x,y\rangle|=\varepsilon
$$
（空项取零），因为投影到 $N^\perp$ 的 $X$ 向量自动垂直于 $A$。若 $\varepsilon<1$，由
$\|x+y\|^2\ge\|x\|^2+\|y\|^2-2\varepsilon\|x\|\|y\|$
得 $\|x\|,\|y\|\le(1-\varepsilon^2)^{-1/2}\|x+y\|$。所以和空间闭，且结合 a) 得所列直和。反之，若和空间闭，连续双射 $X\oplus Y\to X+Y$ 有界逆；若 $\varepsilon=1$，存在单位 $x_j\in X$，使它到 $Y$ 的距离趋零，取相反的投影作 $y_j$ 即违反有界逆。因此闭性和拓扑直和都等价于 $\varepsilon<1$。

计算范数时，$x\mapsto d(x,Y)$ 在 $X$ 的单位向量上的下确界为 $\sqrt{1-\varepsilon^2}$（正交投影公式）。故当 $X,Y$ 均非零，两个斜投影的范数恰为 $(1-\varepsilon^2)^{-1/2}$，添上 $A,D$ 的正交分量仍然如此。题面指数的正号应改为负号；当某个投影的整个值域为零，它的范数为零，其余退化情况下每个非零投影的范数为 $1$。

**c)** 互补空间交换不改变 $\varepsilon$，由习题 6 d)。所以把 b) 用于 $M^\perp,N^\perp$ 即得。

---
