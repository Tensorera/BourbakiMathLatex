## 题面

**第 12 题** ¶

设 K 为域，v 为 K 上的赋值，A 为赋值 v 的环，Γ 为其阶群。

**(a)** 令 $f(\mathbf{X}) = a_{0}\mathbf{X}^{n} + a_{1}\mathbf{X}^{n-1} + \cdots + a_{n}$ 为 A[X] 中满足 $v(a_{0}) = 0$ 且所有根都属于 K 的多项式；令 $x_{i} (1 \leqslant i \leqslant r)$ 为这些不同的根，令 $k_{i}$ 为 $x_{i} (1 \leqslant i \leqslant r)$ 的重数。令

$$
g (\mathbf {X}) = b _ {0} \mathbf {X} ^ {n} + b _ {1} \mathbf {X} ^ {n - 1} + \dots + b _ {n} = b _ {0} (\mathbf {X} - y _ {1}) \dots (\mathbf {X} - y _ {n})
$$

另一个满足  且  属于 K 的 A[X] 中的多项式。证明存在 $v(b_{0}) = 0$$y_{h}$$\lambda_{0} \in \Gamma$，使得对每个不同指标 i、j 的有序对都有 $v(x_{i} - x_{j}) < \lambda_{0}$，并且对所有 $\lambda \geqslant \lambda_{0}$，存在 $\mu \geqslant \lambda$，使得对所有 i 满足 $v(a_{i} - b_{i}) \geqslant \mu$ 时，对 $1 \leqslant i \leqslant r$，恰有 $k_{i}$ 个指标 h 满足 $v(x_{i} - y_{i}) \geqslant \lambda$。（先用两种方法计算 $v(f(y_{h}))$，证明必有某个 i 使 $v(x_{i} - y_{h}) \geqslant \lambda$；然后计算

$$
v \left(\frac {f ^ {\prime} (z)}{f (z)} - \frac {g ^ {\prime} (z)}{g (z)}\right)
$$

在适当的点  处的值。）若进一步除 $z \in \mathbf{K}$ 外均有 ，证明只要 $b_{i} = a_{i}$ 充分大，$i = n - 1$$\lambda_0$ 就两两不同（假设 $y_{h}$ 不是 g 的单根，计算 ）。$f'(y_h)/f(y_h)$$y_{h}$$g$）。

**(b)** 以下假设 $\mathbf{K}$ 是子域 $\mathbf{K}_0$ 的代数闭包，且 $\mathbf{A}_0 = \mathbf{A} \cap \mathbf{K}_0$ 是 Hensel 环。假设多项式 $f$ 属于 $\mathbf{A}_0[\mathbf{X}]$，且在 $\mathbf{K}_0$ 上不可约且可分。令 $z \in \mathbf{K}$ 满足

$$
v (z - v _ {i}) > v (z - x _ {j})
$$

对所有 $j \neq i$ 成立；证明 $\mathrm{K}_0(x_i) \subset \mathrm{K}_0(z)$。（证明 $z - x_i$ 关于 $\mathrm{K}_0(x_i)$ 的所有共轭元都相等。）

**(c)** 假设  可分，并令 $f \in \mathbf{A}_0[\mathbf{X}]$ 为 f 在 $f = a_0 \prod_{i=1}^{\infty} f_i$ 中分解为首一不可约多项式的分解（事实上它们属于 $f$$\mathbf{K}_0[\mathbf{X}]$，参见第五章 § 1，第 3 节，命题 11）。证明（沿用 (a) 的记号）：若 $\mathbf{A}_0[\mathbf{X}]$ 取充分大，则 g 分解为首一$\mu$$g$ 取充分大，则 g 分解为首一

可约因子在 $K_{0}[X]$ 中可写成 $b_{0}\prod_{i=1}^{n}g_{i}$，其中对所有 i，$g_{i}$ 与 $f_{i}$ 次数相同（称为与 f 同类型的分解），并且对所有 i，$f_{i}$ 与 $g_{i}$ 的分裂域相同。（先证明 g 可分；再考虑一个包含 f 与 g 的根的有限 Galois 扩张 $K_{0}$，考察该扩张的 Galois 群如何置换这些根；最后使用 (b)。）

**(d)** 给出一个 f 不可约但不可分的例子，并且对所有 ，存在多项式$f$$\mu \geqslant \lambda_0$，存在多项式

$$
g (\mathbf {X}) = b _ {0} \mathbf {X} ^ {n} + b _ {1} \mathbf {X} ^ {n - 1} + \dots + b _ {n} \in \mathrm{A} _ {0} [ \mathbf {X} ]
$$

使得对所有 i 有 $v(a_{i} - b_{i}) \geqslant \mu$，但它不可约（取 $K_{0}$ 使得 $K \neq K_{0}$，且 K 是 $K_{0}$ 的根式扩张）。

## 解答

---
