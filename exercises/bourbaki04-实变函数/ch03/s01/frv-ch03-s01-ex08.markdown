## 题面

考虑一列集合 $D_{k}$ （ $k \geqslant 1$ ），并对每个 k 考虑两个实值函数 $(x_{1}, \ldots, x_{k}) \mapsto f_{k}(x_{1}, \ldots, x_{k}), \quad (x_{1}, \ldots, x_{k}) \mapsto g_{k}(x_{1}, \ldots, x_{k})$ ，其中 $(x_{1}, \ldots, x_{k}) \in D_{1} \times D_{2} \times \cdots \times D_{k}$ 。假设对每个 k 都存在一个定义在 R 上的实函数 $F_{k}$ ，使得对每个 $\mu \in R$ 及任意的 $a_{1} \in D_{1}, \ldots, a_{k-1} \in D_{k-1}$ ，有

$$
\sup _ {x _ {k} \in \mathrm{D} _ {k}} \left(\mu f _ {k} (a _ {1}, \dots , a _ {k - 1}, x _ {k}) - g _ {k} (a _ {1}, \dots , a _ {k - 1}, x _ {k})\right) = \mathrm{F} _ {k} (\mu) f _ {k - 1} (a _ {1}, \dots , a _ {k - 1}).
$$

（按约定取 $f_0 = 1$ 。）试证：若实数序列 $(\mu_k)$ 与 $(\delta_k)$ 满足条件 $\mathrm{F}_1(\mu_1) = 0$ 与 $\mathrm{F}_k(\mu_k) = \delta_k$ ，则有不等式

$$
\left(\mu_ {1} - \delta_ {2}\right) f _ {1} + \left(\mu_ {2} - \delta_ {3}\right) f _ {2} + \dots + \left(\mu_ {n - 1} - \delta_ {n}\right) f _ {n - 1} + \mu_ {n} f _ {n} \leqslant g _ {1} + g _ {2} + \dots + g _ {n}
$$

它对一切 n 及一切 $x_{k} \in D_{k}$ 成立。

## 解答

固定所给的 $(x_1,\ldots,x_n)$。上确界等式给出，对每个 $k$，
$$
\mu_k f_k(x_1,\ldots,x_k)-g_k(x_1,\ldots,x_k)
\le \delta_k f_{k-1}(x_1,\ldots,x_{k-1}),
$$
其中 $k=1$ 时右端是 $F_1(\mu_1)=0$。将 $k=1,\ldots,n$ 的不等式相加，把右边的 $\delta_{k+1}f_k$ 移到左边，即得所求。

---
