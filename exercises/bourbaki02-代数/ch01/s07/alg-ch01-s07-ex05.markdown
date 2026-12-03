## 题面

设 X 为单元素集。若 n 为整数 $\geqslant1$ ，设 $u_{n}$ 表示 M(X) 中长度为 n 的元素个数。

(a) 对于每一个集合Y，证明

$$
\operatorname{Card} \left(\mathrm{M} _ {n} (\mathrm{Y})\right) = u _ {n}. \operatorname{Card} (\mathrm{Y}) ^ {n}.
$$

（利用习题 3。）

(b) 建立关系

$$
u _ {n} = \sum_ {p = 1} ^ {n - 1} u _ {p} u _ {n - p} \quad \text { for } n \geqslant 2.
$$

(c) \*设 $f(\mathbf{T})$ 是形式幂级数 $\sum_{n=1}^{\infty} u_n \mathbf{T}^n$ 。证明

$$
f (\mathbf {T}) = \mathbf {T} + f (\mathbf {T}) ^ {2}.
$$

由此推出公式

$$
f (\mathrm{T}) = \frac {1}{2} (1 - (1 - 4 \mathrm{T}) ^ {1 / 2}), \quad u _ {n} = \frac {2 ^ {n - 1}}{n !} 1. 3. 5 \dots (2 n - 3) \quad \text { for } n \geqslant 2. *
$$

利用《集合论》III，§ 5，习题 11 得到最后这一结果。

## 解答

**(a)** 由习题 3，一个长度为 $n$ 的字等价于一个长度为 $n$ 的字母序列与一个具有 $n$ 片叶的括号结构。后者有 $u_n$ 个，前者有 $\operatorname{Card}(Y)^n$ 个。两者独立选择即得公式。

**(b)** 对 $n\ge2$，最外层的乘积唯一分成长度 $p$ 与 $n-p$ 的两段，故
$$
u_n=\sum_{p=1}^{n-1}u_pu_{n-p},\qquad u_1=1.
$$

**(c)** 按次数比较系数，递推正是 $f=T+f^2$。在 $\mathbf Q[[T]]$ 中，$1-2f$ 的常数项为 $1$，平方为 $1-4T$，故
$$
f=\frac{1-\sqrt{1-4T}}{2},
$$
其中平方根取常数项为 $1$ 的唯一形式幂级数。对 $n\ge2$ 用形式二项式展开，得到
$$
u_n=-\frac12\binom{1/2}{n}(-4)^n
=\frac{2^{n-1}}{n!}\,1\cdot3\cdot5\cdots(2n-3).
$$

---
