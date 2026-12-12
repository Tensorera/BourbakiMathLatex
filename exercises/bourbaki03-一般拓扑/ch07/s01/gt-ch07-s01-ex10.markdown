## 题面

设 $a$ 是一个实数，$n$ 是一个 $>0$ 的整数，考虑数 $x_{k} = ka - [ka] \in [0, \mathrm{I}[(\mathrm{I} \leqslant k \leqslant n + \mathrm{I})$ 。若 $\mathbf{I}_h$ 表示区间

$$
\left[ \frac {h - \mathrm{I}}{n}, \frac {h}{n} \right] \quad (\mathrm{I} \leqslant h \leqslant n),
$$

证明存在两个不同的指标 $k, k'$ ，使得 $x_k$ 与 $x_{k'}$ 属于同一个区间 $I_h$ （对某个适当的 $h$ 值）。由此推出存在两个整数 $p, q$ ，使得 $1 \leqslant p \leqslant n$ 且 $|pa - q| \leqslant 1 / n$ 。

## 解答

用 $n$ 个互不相交的半开小区间 $[(h-1)/n,h/n)$ 划分 $[0,1)$。$n+1$ 个带指标的点中有两个同落在一个小区间，因而也同属题给的闭 $I_h$。取 $k>k'$，置 $p=k-k'$、$q=\lfloor ka\rfloor-\lfloor k'a\rfloor$，则 $1\le p\le n$，且 $|pa-q|=|x_k-x_{k'}|<1/n$。相同点有不同指标时亦成立。

---
