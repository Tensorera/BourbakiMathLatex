## 题面

对 n 用归纳法证明：对所有整数 n > 0 ，我们有

$$
2 ^ {n} > \frac {1}{2} n (n + 1).
$$

由此推出：若 $a > 1$ 且 $\alpha > 0$ ，则

$$
\lim _ {x \rightarrow + \infty} \frac {a ^ {x}}{x ^ {\alpha}} = + \infty , \quad \lim _ {x \rightarrow + \infty} \frac {\log_ {a} x}{x ^ {\alpha}} = 0
$$

（先对 $a = 2$ 与 $\alpha = 1$ 证明其中的第一个关系）。

## 解答

$n=1,2$ 直接验证。若 $n\ge2$ 且 $2^n>n(n+1)/2$，则
$2^{n+1}>n(n+1)\ge(n+1)(n+2)/2$，完成归纳。对实 $x\to\infty$，$n=\lfloor x\rfloor$ 给 $2^x/x\ge 2^n/(n+1)>n/2$。对任意 $a>1$，以 $x\log_2 a$ 代变量，得 $a^x/x\to\infty$。若 $k$ 为大于 $\alpha$ 的整数，利用
$$
\frac{a^x}{x^\alpha}
=\left(\frac{a^{x/k}}{x/k}\right)^k\frac{x^{k-\alpha}}{k^k}
$$
即得第一个极限。最后令 $y=\log_a x$，则 $x^\alpha=a^{\alpha y}$，利用底数 $a^\alpha>1$ 时 $a^{\alpha y}/y\to\infty$ 的倒数，得到第二个极限。

---
