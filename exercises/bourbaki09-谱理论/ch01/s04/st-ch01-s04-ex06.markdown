## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换幺 Banach 代数。

**a)** 若 j 是 A 的一个幂等元，则 $\exp(2i\pi j)=1$ 且 $\exp(i\pi j)=1-2j$。

**b)** 设 $p \in A$ 使 $\exp(p) = 1$。则 $\mathrm{Sp}_{\mathrm{A}}(p)$ 由形如 $2in\pi$（其中 $n \in Z$）的有限多个点组成。

**c)** 对 $\lambda \notin \mathrm{Sp}_{\mathrm{A}}(p)$，我们有：

$$
\int_ {0} ^ {1} \exp (t (p - \lambda 1)) d t = (1 - \exp (- \lambda)) (\lambda 1 - p) ^ {- 1}.
$$

**d)** 由此推出 $\mathrm{Sp}_{\mathbf{A}}(p)$ 的每一点都是预解式 $\mathrm{R}(p,\lambda)$ 的单极点，进而存在整数 $m \geqslant 0$、整数 $n_{k} \in Z$ 以及两两正交的幂等元 $j_{k}$（对 $1 \leqslant k \leqslant m$），使得

$$
p = 2 i \pi \sum_ {k} n _ {k} j _ {k}.
$$

## 解答

**a)** 对幂等元 $j$，高于零次的幂都是 $j$，故 $\exp(tj)=1+(e^t-1)j$。取题中的两个 $t$ 即得。

**b)** 全纯谱映射定理给出 $e^{\operatorname{Sp}(p)}=\{1\}$，所以谱含于 $2\pi i\mathbb Z$；其紧性保证有限。

**c)** 对指数逐项求导，
$$
(p-\lambda 1)\int_0^1 e^{t(p-\lambda1)}\,dt=e^{-\lambda}1-1.
$$
若 $\lambda$ 在预解集中，移项并乘逆即得题式。

**d)** c) 的积分关于 $\lambda$ 为整函数，而 $1-e^{-\lambda}$ 在 $2\pi i\mathbb Z$ 各点只有一阶零。因此预解式在谱点至多有单极点，又谱点不能是可去奇点（若可去，取极限可得有界逆），故确为单极点。各极点的留数 $j_k$ 是 Riesz 谱投影，幂等、两两正交，和为 $1$。单极点使 $(p-2\pi i n_k)j_k=0$，例如比较 $(\lambda-p)R(p,\lambda)=1$ 的留数。于是 $p=\sum_k pj_k=2\pi i\sum_k n_k j_k$。

---
