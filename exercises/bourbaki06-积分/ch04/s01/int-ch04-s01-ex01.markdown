## 题面

试证：若 $f$ 与 $g$ 是两个数值函数 $\geqslant 0$（定义在 $X$ 上），而 $\mu$ 是 $X$ 上的一个正测度，则

$$
\mu^ {*} (\sup (f, g)) + \mu^ {*} (\inf (f, g)) \leqslant \mu^ {*} (f) + \mu^ {*} (g).
$$

由此推出：若 A 与 B 是 X 的任意子集，则

$$
\mu^ {*} (\mathrm{A} \cup \mathrm{B}) + \mu^ {*} (\mathrm{A} \cap \mathrm{B}) \leqslant \mu^ {*} (\mathrm{A}) + \mu^ {*} (\mathrm{B})
$$

（参见 §4, 习题 8 d)）。

## 解答

若右边无穷，不等式直接成立。否则给定 $\epsilon>0$，由上积分定义取下半连续非负上界 $h\ge f,\ k\ge g$，满足 $\mu^*(h)\le\mu^*(f)+\epsilon,\ \mu^*(k)\le\mu^*(g)+\epsilon$。$\max(h,k)$、$\min(h,k)$ 仍下半连续，且分别控制 $\max(f,g)$、$\min(f,g)$。由下半连续函数上的上积分可加性，
\[
\mu^*(\max(f,g))+\mu^*(\min(f,g))
\le\mu^*(\max(h,k)+\min(h,k))
=\mu^*(h)+\mu^*(k).
\]
这里用到 $\max(h,k)+\min(h,k)=h+k$。令 $\epsilon\downarrow0$ 即得第一式。取 $f=\mathbf 1_A,g=\mathbf 1_B$，其最大、最小分别是并集、交集的指示函数，得到第二式。

---
