## 题面

设 p 与 q 是任意两个有限实数 > 0，并设 $f(x_{1}, x_{2}, \ldots, x_{n})$ 是定义在 $R^{n}$ 上的连续数值函数。

**a)** 设 $\mu$ 是 $X = [0,1]$ 上的 Lebesgue 测度。为使对每个由 $n$ 个函数 $g_k \in \mathcal{L}^p$ 组成的组，函数 $f(g_1, g_2, \ldots, g_n)$ 都属于 $\mathcal{L}^q$，必要且充分的是存在数 $a > 0$，使得

$$
\left| f \left(x _ {1}, \dots , x _ {n}\right) \right| ^ {q} \leqslant a \left(1 + \left| x _ {1} \right| + \dots + \left| x _ {n} \right|\right) ^ {p}.
$$

（为证条件必要，用反证法，假设对每个整数 $m > 0$，存在点 $(x_{1m},\ldots ,x_{nm})$（$\mathbf{R}^n$ 中的），使得

$$
| f (x _ {1 m}, \dots , x _ {n m}) | ^ {q} \geqslant m (1 + | x _ {1 m} | + \dots + | x _ {n m} |) ^ {p}.
$$

证明此时在 X 中将存在一列两两不相交的区间 $(\mathrm{A}_{m})$，使得在令 $g_{k}(t)=x_{km}$（对每个 $t\in A_{m}$）且 $g_{k}(t)=0$（对不属于任何 $A_{m}$ 的点 t）后，每个函数 $g_{k}$ 都属于 $L^{p}$，但 $f(g_{1},\ldots,g_{n})$ 不属于 $L^{q}$。）

**b)** 设 $\mu$ 是 $\mathbf{R}$ 上的 Lebesgue 测度。为使对每个由 $n$ 个函数 $g_k \in \mathcal{L}^p$ 组成的组，函数 $f(g_1, \ldots, g_n)$ 都属于 $\mathcal{L}^q$，必要且充分的是存在数 $b > 0$，使得

$$
\left| f \left(x _ {1}, \dots , x _ {n}\right) \right| ^ {q} \leqslant b \left(\left| x _ {1} \right| + \left| x _ {2} \right| + \dots + \left| x _ {n} \right|\right) ^ {p}
$$

（方法相同。）

## 解答

写 $S(x)=\sum_{k=1}^n|x_k|$。在 a)、b) 的所给增长条件下，分别由
$$
(1+S)^p\le C_{p,n}(1+\textstyle\sum_k|x_k|^p),\qquad
S^p\le C_{p,n}\textstyle\sum_k|x_k|^p
$$
及连续函数复合的可测性得到充分性。

**a)** 若不存在 $a$，取点 $x_m$ 使 $|f(x_m)|^q\ge2^m(1+S(x_m))^p$。在 $[0,1]$ 中取两两不交的区间 $A_m$，长度为 $2^{-m}/(1+S(x_m))^p$，这可行因为总长度不超过 $1$。在 $A_m$ 上令 $g_k=x_{km}$，在其余处为零，则 $\int |g_k|^p\le\sum_m 2^{-m}<\infty$。然而 $\int |f(g_1,\ldots,g_n)|^q\ge\sum_m1=\infty$，矛盾。

**b)** 对全零函数组先得 $f(0)=0$。否则其像是非零常数，在 $\mathbf R$ 上不属于 $\mathcal L^q$。若仍无增长界，取 $x_m\ne0$ 使 $|f(x_m)|^q\ge2^m S(x_m)^p$。在 $\mathbf R$ 上可取两两不交的区间，长度为 $2^{-m}/S(x_m)^p$，因为这些数逐个有限且可依次置于前面各段的右方。照 a) 定义 $g_k$，相同的积分估计给出矛盾。

---
