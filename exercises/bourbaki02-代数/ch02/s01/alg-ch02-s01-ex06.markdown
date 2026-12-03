## 题面

给定一个 A-模 E，设 $\gamma(E)$ 表示 E 的生成系的基数中的最小者。

(a) 若 $0 \to \mathbf{E} \to \mathbf{F} \to \mathbf{G} \to 0$ 是 A-模的正合序列，则

$$
\gamma (\mathbf {G}) \leqslant \gamma (\mathbf {F}) \leqslant \gamma (\mathbf {E}) + \gamma (\mathbf {G}).
$$

给出一个乘积 $\mathbf{F} = \mathbf{E} \times \mathbf{G}$ 的例子，使得 $\gamma(\mathbf{E}) = \gamma(\mathbf{F}) = \gamma(\mathbf{G}) = 1$ （取 $\mathbf{E}$ 和 $\mathbf{G}$ 为 $\mathbf{Z}$ 的商模 ）.

(b) 若 $\mathbf{E}$ 是子模族 $(\mathrm{F}_{\lambda})_{\lambda \in L}$ 的和，则 $\gamma (\mathbf{E})\leqslant \sum_{\lambda \in L}\gamma (\mathbf{F}_{\lambda}).$

(c) 若 $\mathbf{M}$ 和 $\mathbf{N}$ 是模 $\mathbf{E}$ 的子模，证明

$$
\sup (\gamma (\mathbf {M}), \gamma (\mathbf {N})) \leqslant \gamma (\mathbf {M} \cap \mathbf {N}) + \gamma (\mathbf {M} + \mathbf {N}).
$$

## 解答

**(a)** 任何 $F$ 的生成系在满射 $F\to G$ 下的像生成 $G$，故 $\gamma(G)\le\gamma(F)$。取 $E,G$ 的最小基数生成系，把后者逐个提升到 $F$。任一 $f\in F$ 可减去这些提升元的线性组合，使结果落在 $E$ 的像中。故两组元素合起来生成 $F$，给出上界。例取 $E=\mathbb Z/2\mathbb Z$、$G=\mathbb Z/3\mathbb Z$，则 $E\times G\simeq\mathbb Z/6\mathbb Z$。三个模都非零且单生成。

**(b)** 各 $F_\lambda$ 的最小基数生成系的并生成它们的和，且该并的基数不超过各基数之和。

**(c)** 序列

$$
0\longrightarrow M\cap N
\xrightarrow{x\mapsto(x,-x)}M\oplus N
\xrightarrow{(m,n)\mapsto m+n}M+N\longrightarrow0
$$

正合。由 (a)，$\gamma(M\oplus N)\le\gamma(M\cap N)+\gamma(M+N)$。又 $M,N$ 都是 $M\oplus N$ 的商，由 (a) 的下界分别得到所求，取二者的上确界即可。

---
