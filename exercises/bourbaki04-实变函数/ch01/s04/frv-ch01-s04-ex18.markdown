## 题面

设 $f$ 是区间 $\mathrm{I} \subset \mathbf{R}$ 上的凸函数，$g$ 是包含 $f(\mathrm{I})$ 的区间上的递增凸函数；证明 $g \circ f$ 在 $\mathrm{I}$ 上凸。

## 解答

对 $z=(1-t)x+t y$，先由 $f$ 凸得 $f(z)\le(1-t)f(x)+t f(y)$。$g$ 的定义区间含这些值和组合，由 $g$ 不减及凸，
$$
g(f(z))\le g((1-t)f(x)+t f(y))
\le(1-t)g(f(x))+t g(f(y)).
$$
这就是复合函数的凸性。

---
