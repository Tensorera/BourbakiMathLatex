## 题面

a) 假设对每个非零的 $n \in \mathbf{Z}$ ，关系 $n\xi = 0$ 蕴含 $\xi = 0$ （在 $\mathbf{A}$ 中）。证明映射 $f \mapsto f(\mathrm{D}_1, \ldots, \mathrm{D}_n)$ 是多项式代数 $\mathbf{A}[\mathbf{X}_1, \ldots, \mathbf{X}_n] = \mathbf{E}$ 到 $\mathbf{A}$ 上的自同态代数（即 $\mathbf{A}$ -模 $\mathbf{E}$ 的自同态代数）中的单同态（对 $n$ 用归纳法）。

b) 设 $m$ 为整数 $\geqslant 1$ ，使得 $m: 1 = 0$ （在 $\mathbf{A}$ 中）。证明 $\mathrm{D}_i^m = 0$ 对每个偏导数 $\mathrm{D}_i$ ( $1 \leqslant i \leqslant n$ ) 在 $\mathbf{A}[\mathbf{X}_1, \ldots, \mathbf{X}_n]$ 中成立。

## 解答

**(a)** 各偏导算子 $D_i$ 是 $A$-线性的且两两可交换，故 $f\mapsto f(D_1,\ldots,D_n)$ 给出含幺 $A$-代数同态。若 $f=\sum_\alpha a_\alpha X^\alpha$，对任一多重指标 $\beta$ 考察 $f(D)X^\beta$ 的常数项。只有 $\alpha=\beta$ 一项能贡献，所得系数是

$$
a_\beta\prod_i\beta_i! .
$$

若 $f(D)=0$，此式对所有 $\beta$ 为零。每个乘数 $\prod_i\beta_i!$ 都是正整数，由无整数挠元的假设知 $a_\beta=0$。故同态单射。

**(b)** 在任一单项式上，若对应于 $X_i$ 的指数 $j<m$，作用 $m$ 次后为零。若 $j\geqslant m$，则产生的系数乘数为 $j(j-1)\cdots(j-m+1)=m!\binom jm$。因 $m\cdot1_A=0$，此乘数在 $A$ 中为零。因此 $D_i^m$ 消去所有单项式，即为零算子。

---
