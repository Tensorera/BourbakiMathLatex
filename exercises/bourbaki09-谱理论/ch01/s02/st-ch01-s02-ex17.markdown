## 题面

对每个 $x \in A$，我们令：

$$
\lambda (x) = \inf _ {y \neq 0} \frac {\| x y \|}{\| y \|} \quad \lambda^ {\prime} (x) = \inf _ {y \neq 0} \frac {\| y x \|}{\| y \|}.
$$

**a)** 我们有

$$
| \lambda (x) - \lambda (y) | \leqslant \| x - y \|, \quad | \lambda^ {\prime} (x) - \lambda^ {\prime} (y) | \leqslant \| x - y \|,
$$

$$
\lambda (x) \lambda (y) \leqslant \lambda (x y) \leqslant \| x \| \lambda (y), \quad \lambda^ {\prime} (x) \lambda^ {\prime} (y) \leqslant \lambda^ {\prime} (x y) \leqslant \lambda^ {\prime} (x) \| y \|.
$$

**b)** A 中的左（相应地，右）拓扑零因子所成的集合是闭集。

## 解答

a) 对每个单位向量 $z$，有 $|\|xz\|-\|yz\||\le\|x-y\|$，取下确界得第一式，右式同理。因为 $\|xyz\|\ge\lambda(x)\|yz\|\ge\lambda(x)\lambda(y)\|z\|$，得左乘下界；而 $\|xyz\|\le\|x\|\|yz\|$，得左乘上界。右乘不等式按相反次序相同。

b) 两类拓扑零因子分别为 $\lambda^{-1}(0)$ 与 $(\lambda')^{-1}(0)$。a) 证明这两个函数连续，故两集合闭。

---
