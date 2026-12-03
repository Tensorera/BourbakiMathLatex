## 题面

称有理数 $r$ 是 $p$ 进整数（Gen.~Top., III, p.~322, exerc. 23）（$p$ 为素数），意思是当把 $r$ 表成既约分数时其分母不被 $p$ 整除；记 $r \equiv 0 \pmod{p}$ 以表示 $r/p$ 是 $p$ 进整数这一事实，而 $r \equiv r' \pmod{p}$ 按定义等价于 $r - r' \equiv 0 \pmod{p}$ 。

a) 设 $m$ 是有理整数；函数 $F_{m}(z) = \frac{m}{e^{mz} - 1} - \frac{1}{e^{z} - 1}$ 在 $|z|$ 充分小时解析，因而可以写成在 0 的一个邻域上收敛的幂级数

$$
\mathrm{F} _ {m} (z) = \sum_ {n = 1} ^ {\infty} (m ^ {n} - 1) \frac {b _ {n}}{n} \frac {z ^ {n - 1}}{(n - 1) !}.
$$

证明在 0 的一个邻域上也有

$$
\mathrm{F} _ {m} (z) = \sum_ {n = 0} ^ {\infty} c _ {n} (e ^ {z} - 1) ^ {n}
$$

其中 $c_{n}$ 是 $p$ 进整数；由此推出数 $a_{n} = (m^{n} - 1)\frac{b_{n}}{n}$ 是 $p$ 进整数；此外，有 $a_{n + p - 1} \equiv a_{n} (\mathrm{mod.} p)$ 。

$$
\frac {b _ {n + p - 1}}{n + p - 1} \equiv \frac {b _ {n}}{n} \pmod {p}
$$

b) 由 a) 推出：若 $p - 1$ 不整除 $n$ ，则 $b_{n} / n$ 是 $p$ 进整数，并且有（库默尔同余）。（取 $m$ 为 mod. $p$ 类是 $\mathbf{Z} / p\mathbf{Z}$ 的可逆元素所成乘法群的生成元的整数（Alg., VII. 12）。）

## 解答

---
