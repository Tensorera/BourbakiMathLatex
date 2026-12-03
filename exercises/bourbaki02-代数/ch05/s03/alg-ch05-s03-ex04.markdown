## 题面

设 F 是域 E 的一个超越扩域。证明

$$
[ \mathrm{F}: \mathrm{E} ] \geqslant \operatorname * {S u p} (\operatorname{Card} (\mathrm{E}), \operatorname{Card} (\mathbf {N}))
$$

若扩张 F 可由一族可数的元素生成，则等号成立。（利用 IV，第 89 页，习题 7。）

## 解答

取 $t\in F$ 在 $E$ 上超越。其所有非负整数幂线性无关，故 $[F:E]\ge\aleph_0$。另有一族按 $a\in E$ 标号的独立向量 $(t-a)^{-1}$。若有限个不同 $a_i$ 满足 $\sum_i c_i/(t-a_i)=0$，乘以所有分母，得到 $E[T]$ 中的恒等式。代 $T=a_i$，只有第 $i$ 项可能非零，且其余因子乘积非零，故 $c_i=0$。因此 $[F:E]\ge |E|$。

若 $F$ 由可数族作为域生成，每个元素可由有限多个生成元和系数作有理表达，故 $|F|\le\max(|E|,\aleph_0)$。向量空间维数不超过其集合基数，与前面下界相合，得到等号。

---
