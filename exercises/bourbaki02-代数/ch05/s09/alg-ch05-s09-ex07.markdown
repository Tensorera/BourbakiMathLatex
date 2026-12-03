## 题面

设 K 是特征为 0 的域， $\alpha$ , $\beta$ , $\xi$ 是 K 的一个代数闭包中的三个元素，使得 $[\mathbf{K}(\alpha):\mathbf{K}] = 2$ , $[\mathbf{K}(\beta):\mathbf{K}] = 3$ , $[\mathbf{K}(\xi):\mathbf{K}] = n > 1$ ；用 $\alpha'$ （相应地 $\beta'$ , $\beta''$ ) 表示唯一的共轭元 $\neq \alpha$ （ $\alpha$ 的）（相应地，那些共轭元 $\neq \beta$ （ $\beta$ 的））.

a) 证明： $[\mathbf{K}(\alpha, \xi): \mathbf{K}] = n$ 如果 $\alpha \in \mathbf{K}(\xi)$ ，否则 $[\mathbf{K}(\alpha, \xi): \mathbf{K}] = 2n$ 。

b) 证明： $[\mathbf{K}(\beta,\xi):\mathbf{K}]=n$ 如果 $\beta\in\mathbf{K}(\xi)$ ；$[\mathbf{K}(\beta,\xi):\mathbf{K}]=2n$ 如果 $\beta\in\mathbf{K}(\xi)$ 并且 $\beta'$ , $\beta''$ 中恰有一个属于 $\mathbf{K}(\xi)$ ；最后 $[\mathbf{K}(\beta,\xi):\mathbf{K}]=3n$ 如果三个元素 $\beta$ , $\beta'$ , $\beta''$ 中没有一个属于 $\mathbf{K}(\xi)$ .

c) 如果 $d$ 是 $\beta$ 的极小多项式的判别式，证明 $\mathbf{K}(\beta, \beta') = \mathbf{K}(\beta, \sqrt{d})$ .

$d$ ) 证明 $\mathbf{K}(\beta, \beta') = \mathbf{K}(\beta - \beta')$ .

e) 如果 $n = 2$ 且 $\alpha \notin \mathbf{K}(\xi)$ ，证明 $\mathbf{K}(\alpha, \xi) = \mathbf{K}(\alpha + \xi)$ .

f) 证明： $\mathbf{K}(\alpha, \beta) = \mathbf{K}(\alpha + \beta)$ .

$g$ ) 证明 $\mathbf{K}(\alpha ,\beta) = \mathbf{K}(\alpha \beta)$ ，除非 $\alpha = aj$ 且 $\beta^3 = b$ ，其中 $a,b$ 是 $\mathbf{K}$ 的元素且 $j^3 = 1$ .

## 解答

设 $L=K(\xi)$。

**(a)** $\alpha$ 在 $L$ 上的次数为 $1$ 或 $2$，分别对应 $\alpha$ 是否属于 $L$；乘以 $[L:K]=n$ 即得。

**(b)** 若 $\beta\in L$，次数为 $n$。中间情形题面第二次出现的“$\beta\in L$”应为“$\beta\notin L$”。此时若三根中恰有一个属于 $L$，从三次式除去该线性因子，所余两根都不在 $L$，故其二次式不可约，得到 $2n$。若无根在 $L$，则三次式在 $L$ 上不可约，得到 $3n$。两根在 $L$ 会迫使第三根也在 $L$，因为三根的和在 $K$。

**(c)** 记首一极小式为 $f$。判别式的平方根可取 $(\beta-\beta')(\beta-\beta'')(\beta'-\beta'')$。前两因子的积为 $f'(\beta)\in K(\beta)^\times$。所以添加平方根等价于添加 $\beta'-\beta''$，而 $\beta'+\beta''\in K(\beta)$，故也等价于添加 $\beta'$。

**(d)** 在分裂域的 Galois 群中，任何交换两根的置换都不能固定 $\beta-\beta'$：交换这两根会将其变为负值，其余两种交换会使一根等于另一根。若一个三循环固定它，则三个循环差相等，和为零，特征零迫使每个差为零，也不可能。故固定子群平凡，$\beta-\beta'$ 生成分裂域 $K(\beta,\beta')$。

**(e)** 两个不同的二次域的复合域为双二次扩张。只共轭其中一个生成元显然改变和。若同时共轭却不改变和，则 $\alpha-\alpha'=\xi'-\xi$ 落在两个二次域的交 $K$ 内。它却非零且在二次共轭下变号，矛盾。因此和的四个共轭像全不同，生成整个复合域。

**(f)** 复合域的次数为 $6$，因为它的次数为 $2,3$ 的公倍数且至多为 $6$。若两个不同嵌入使 $\alpha+\beta$ 像相同，它们必须分别把 $\alpha$ 送到不同的根，也把 $\beta$ 送到不同的根。但这会使两个三次根之差落入二次域，与 (d) 所示该差生成三次式的分裂域矛盾（其次数被 $3$ 整除）。故和的次数为 $6$。

**(g)** 令 $z=\alpha\beta$。若它未生成复合域，且添加 $\alpha$ 就能由 $z$ 恢复 $\beta$，则由次数塔只能有 $[K(z):K]=3$ 及 $[K(\alpha,\beta):K(z)]=2$。这个二次扩张的非平凡自同构交换 $\alpha,\alpha'$，并把 $\beta$ 变为 $\lambda\beta$，其中 $\lambda=\alpha/\alpha'\ne1$。设 $f(T)=T^3+c_2T^2+c_1T+c_0$ 为 $\beta$ 的极小式，它在 $K(\alpha)$ 上仍不可约。于是 $f(\lambda T)=\lambda^3 f(T)$，因为两边在 $\beta$ 处为零且最高系数相同。$c_0\ne0$ 使 $\lambda^3=1$，其余两项给出 $c_1=c_2=0$，所以 $\beta^3\in K$。令 $j=\lambda^2$，则其二次共轭为 $j^{-1}$，且 $j/j^{-1}=\lambda$。因此 $\alpha/j$ 固定于二次共轭，是 $K$ 中的 $a$，即 $\alpha=aj$。反过来，这种例外情形确实使 $(\alpha\beta)^3\in K$，故积的次数至多三。

---
