## 题面

沿用习题 8 的记号，设 $\mathbf{M} \subset \mathbf{L}$ 是一个子扩张。令 $m = \operatorname{tr} \cdot \deg_k \mathbf{M}$ ，$n = \operatorname{tr} \cdot \deg_k \mathbf{L}$ ，$r = n - m$ 。设 $x_1, \ldots, x_n$ （在 $\mathbf{L}$ 中）使得 $\mathbf{L}$ 是 $k(x_1, \ldots, x_n) = \mathbf{K}$ 的一个可分代数扩张。

a) 证明：若有必要，在将 $x_{i}$ 重新编号后，我们可以假设 $L$ 在 $M(x_{1},\ldots ,x_{r})$ 上是代数的。

b) 证明存在一个有限生成的子扩张 $\mathbf{N} \subset \mathbf{M}$ ，使得：

$\alpha)$ L 在 $\mathbf{N}(x_1,\dots,x_s)$ 上是代数的；

$\beta)$ $\mathbf{K}' = \mathbf{K}(\mathbf{N}(x_1,\dots,x_r))$ 是 $\mathbf{N}(x_1,\dots,x_r)$ 的一个有限扩张；

$\gamma)$ 典范同态 $\mathbf{K}^{\prime}\otimes_{\mathbf{N}(x_1,\ldots ,x_r)}\mathbf{M}(x_1,\dots,x_r)\to \mathbf{K}(\mathbf{M}(x_1,\dots,x_r)) = \mathbf{K}''$ 是双射的。

c) 设 N 为 b) 中那样的一个子扩张。依次证明：$K''$ 是 $K'$ 的可分代数扩张（因为 L 在 K 上可分）；$M(x_{1}, \ldots, x_{r})$ 是 $N(x_{1}, \ldots, x_{r})$ 的可分代数扩张（利用 b)，$\gamma)$）；以及 M 是 N 的可分代数扩张。d) 证明 M 是一个纯超越扩张的可分代数扩张（利用 c) 以及 N 是 k 的有限生成可分扩张这一事实）。

## 解答

**a)** $L$ 在 $M(x_1,\ldots,x_n)$ 上代数，故在 $x_1,\ldots,x_n$ 中可选出 $L/M$ 的超越基。其大小是 $n-m=r$，重编号为 $x_1,\ldots,x_r$。

**b)** 记 $U=(x_1,\ldots,x_r)$，$D=M(U)$，则 $K''=D(x_{r+1},\ldots,x_n)$ 为 $D$ 的有限扩张。取 $D$-基 $w_1,\ldots,w_d$，其中 $w_1=1$。选取有限生成的 $k$-子扩张 $N\subset M$，使 $D_0=N(U)$ 包含以下有限个有理函数的所有系数数据：一是 $w_i$ 写成关于 $x_1,\ldots,x_n$ 的有理函数时用到的 $D$ 中系数，二是各个 $w_iw_j$ 以及各个 $x_{r+1},\ldots,x_n$ 依基 $(w_i)$ 展开的系数。具体地，对每个这样的 $D$ 中系数选其在 $M(U)$ 中的有理表示，将表示中涉及的 $M$ 元素加入 $N$ 的生成元。

于是 $w_i\in K'=D_0(x_{r+1},\ldots,x_n)$，且其 $D_0$-张成是 $K'$ 中的有限维含幺子代数。它是整环，故是域，又包含所有生成元，故等于 $K'$。$(w_i)$ 在 $D$ 上无关，故在 $D_0$ 上亦无关，所以它是 $K'/D_0$ 的基。两侧经基 $(w_i)$ 比较即得 $\gamma)$，上式亦证明 $\beta)$。由于 $L/K$ 代数以及 $K'/D_0$ 有限，$L/D_0$ 代数，得到 $\alpha)$，其中题面 $x_s$ 可取 $s=r$。

**c)** $K''\subset L$ 且 $K\subset K'$，而 $L/K$ 可分代数，故 $K''/K'$ 可分代数。由 $\gamma)$，$D$ 中任一元素在 $D_0$ 上的极小多项式经扩张到 $K'$ 仍不可约，因而由 $K''/K'$ 的可分性可知原多项式可分。故 $D/D_0$ 可分代数。取 $a\in M$，$U$ 在 $M$ 上代数无关，故 $a$ 在 $N(U)$ 上代数意味着 $a$ 在 $N$ 上代数，且其在 $N$ 上的极小多项式仍是在 $N(U)$ 上的极小多项式。由 $D/D_0$ 可分可知 $a/N$ 可分。于是 $M/N$ 可分代数。

**d)** $N/k$ 有限生成且可分，因为 $N$ 是可分扩张 $L/k$ 的子扩张。可分超越基定理给出 $N/k$ 的一个有限可分超越基，按 c) 和可分代数扩张的传递性，它也是 $M/k$ 的可分超越基。

---
