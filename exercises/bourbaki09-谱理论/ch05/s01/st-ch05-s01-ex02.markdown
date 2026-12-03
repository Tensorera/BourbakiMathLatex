## 题面

令 $\pi$ 为 G 在希尔伯特空间 E 上的酉表示，且 $x \in E$ 的范数为 1，并满足

$$
\sup _ {g \in \mathrm{G}} \| \pi (g) x - x \| \leqslant 1.
$$

存在非零的 G-不变向量 $y \in E$。

## 解答

设 $C$ 为轨道 $\{\pi(g)x:g\in G\}$ 的闭凸包。每个 $\pi(g)$ 是等距映射且把 $C$ 映到自身，故 $C$ 中与 $0$ 距离最小的唯一向量 $y$ 被所有 $\pi(g)$ 固定。由题设，
$$
\operatorname{Re}\langle x,\pi(g)x\rangle
=1-\frac12\|\pi(g)x-x\|^2\ge\frac12.
$$
这个闭半空间包含整个 $C$，故 $y\ne0$。

---
