## 题面

**第 6 题** ¶

本练习中, l 表示一个 $\neq2$ 的素数. 若 a 是一个 $\neq0$ 的整数, 令 $v_{l}(a)$ 表示 a 的 l 进赋值, 即满足 $a\equiv0\pmod{l^{e}}$ 的最大整数 e.

**(a)** 令 $m$ 为一个 $\geqslant 1$ 的整数. 记

$$
\begin{array}{l l} \varepsilon (l, m) = 0 & \text { if } m \neq 0 (\mathrm{mod} (l - 1)) \\ \varepsilon (l, m) = v _ {l} \left(\frac {m}{l - 1}\right) + 1 & \text { if } m \equiv 0 (\mathrm{mod} (l - 1)). \end{array}
$$

证明若 x 是与 l 互素的整数, 则$x$$l$

$$
v _ {l} (x ^ {m} - 1) \geqslant \varepsilon (l, m)
$$

并且若 x 在循环群 $x$$(\mathbf{Z} / l^2\mathbf{Z})^*$ 中的像是该群的生成元, 则等号成立.

**(b)** 令 $n$ 为一个 $\geqslant 1$ 的整数. 记

$$
r (l, n) = \sum_ {m = 1} ^ {n} \varepsilon (l, m).
$$

证明

$$
r (l, n) = \left[ \frac {n}{l - 1} \right] + \left[ \frac {n}{l (l - 1)} \right] + \left[ \frac {n}{l ^ {2} (l - 1)} \right] + \dots
$$

其中符号 $[\alpha]$ 表示实数 $\alpha$ 的整数部分. 证明若 x 是与 l 互素的整数, 则

$$
v _ {l} ((x ^ {n} - 1) (x ^ {n - 1} - 1) \dots (x - 1)) \geqslant r (l, n)
$$

并且若 x 在 $x$$(\mathbf{Z} / l^2\mathbf{Z})^*$ 中的像是该群的生成元, 则等号成立.

**(c)** 在练习 5 (c) 的记号下, 证明 $l^{r(l,n)}$ 是当 p 为 $l$ 的素数时整除所有 $a_{n}(p)$ 的 l 的最大幂 (或者对所有充分大的 p, 这两种说法等价). (对 $p$$\neq 1$$p$$x = p$ 应用 (b); 然后选取 p, 使它在 $p$$(\mathbf{Z}/l^2\mathbf{Z})^*$ 中的像是该群的生成元; 根据算术级数定理这是可能的.†)

**(d)** 令 $\bar{\Gamma}$ 为 $\mathbf{GL}(n, \mathbf{Q})$ 的有限子群, 令 $l^e$ 为整除 $l$$\Gamma$ 的阶的最大 l 幂. 证明 $e \leqslant r(l, n)$. (利用练习 5 证明 $l^e$ 整除所有 $a_n(p)$, 然后应用上面的 (c).)

**(e)** 反之, 证明存在 $l$ 的有限 l-子群 $\Gamma_{i,n}$, 其阶为 $\mathbf{GL}(n,\mathbf{Q})$$l^{d,l,n}$. (将其归约为 n 形如 $n$$l^a (l - 1)$ 且 $a\geqslant 0$ 的情形. 将 $\mathbf{Q}^{\mathrm{n}}$ 分解为 $l^a$ 个 $\mathbf{Q}^{j - 1}$ 的副本之和, 并利用这一分解在 $\mathbf{Q}^{\mathrm{n}}$ 上定义对称群 $\mathrm{H}_{l,n}$$\mathfrak{S}_{la}$ 与群 $(\mathbf{Z} / l\mathbf{Z})^{a}$ 的半直积  的作用. 令 $\Gamma_{l,n}$ 为 $l$$\mathrm{H}_{l,n}$ 的一个 Sylow l-子群.)

证明若 n 为偶数, 则 $n$$\Gamma_{l,n}$ 包含于 $\mathbf{Sp}(n,\mathbf{Z})$ 的某个共轭子群中.

**(f)** *令 $\Gamma$ 为 $\mathbf{GL}(n, \mathbf{Q})$ 的有限子群, 且是一个 l-群. 证明 $l$$\Gamma$ 共轭于 $\Gamma_{l,n}$ 的某个子群. (首先利用适当的模 p 约化, 证明 $p$$\Gamma$ 的约化是 $\Gamma_{l,n}$ 的某个共轭子群的约化的有限子群; 然后使用 $\Gamma$ 在 $\mathbf{Q}^{n}$ 上的表示的特征标.) 特别地, $\mathbf{GL}(n, \mathbf{Q})$ 中阶为 $l^{(l,n)}$ 的每个子群都共轭于 $\Gamma_{l,n*}$.

## 解答

---
