## 题面

确定环 Z 与环 $Z \times Z$ 的自同态。更一般地，若 I 与 J 是有限集，确定环 $Z^{1}$ 到环 $Z^{J}$ 中的同态。

## 解答

按本书约定，环同态保持单位元。$\mathbb Z$ 的自同态只能是恒等映射，因为它由 $1$ 的像决定。

一般地，若 $i\in I$，令 $e_i$ 为 $\mathbb Z^I$ 中第 $i$ 坐标为 $1$、其余为 $0$ 的元。对一个同态 $h\colon\mathbb Z^I\to\mathbb Z$，各 $h(e_i)$ 都是整数中的幂等元 $0$ 或 $1$，而 $\sum_i h(e_i)=h(1)=1$，恰有一个为 $1$。对任意 $x=(x_i)$，由加法性得 $h(x)=\sum_i x_i h(e_i)$，所以 $h$ 是某个坐标投影。

因此 $\mathbb Z^I\to\mathbb Z^J$ 的同态和函数 $\sigma\colon J\to I$ 一一对应，具体为 $x\mapsto (x_{\sigma(j)})_{j\in J}$。若 $J=\varnothing$，唯一同态是到零环的映射，对应空函数。若 $I=\varnothing$ 而 $J\ne\varnothing$，保持单位元的同态不存在。特别地，$\mathbb Z^2$ 的自同态是 $(a,b)\mapsto(a,b),(b,a),(a,a),(b,b)$。

---
