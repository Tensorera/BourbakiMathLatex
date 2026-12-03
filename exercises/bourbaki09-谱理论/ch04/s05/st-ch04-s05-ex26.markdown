## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们用 $x$ 表示 $\mathbf{R}_{+}$ 的恒等函数。

**a)** 设 $\nu$ 为 $R_{+}$ 上的正测度，使 $x^{n}$ 是 $\nu$ -可积的（对每个整数 $n \geqslant 0$ ）。记 $\mu_{n} = \nu(x^{n})$ 。对每个整数 $n \geqslant 0$ 与所有复数 $a_{0}, \ldots, a_{n}$ ，我们有

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} \overline {{a}} _ {i} a _ {j} \mu_ {i + j} \geqslant 0
$$

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} \overline {{a}} _ {i} a _ {j} \mu_ {i + j + 1} \geqslant 0.
$$

**b)** 若 $(\mu_{n})_{n\geqslant0}$ 是满足上一问题条件的实数序列，则存在正测度 $\nu$ （在 $R_{+}$ 上），使 $\mu_{n}=\nu(x^{n})$ （对所有 $n\in N$ ）。（“斯蒂尔切斯矩问题”；利用习题 21 的方法，并借助弗里德里希斯扩张。）

## 解答

**(a)** 令 $p(X)=\sum_{j=0}^n a_jX^j$。两式的左端分别是 $\int |p(x)|^2\,d\nu(x)$ 和 $\int x|p(x)|^2\,d\nu(x)$。它们存在且非负。

**(b)** 令 $L(X^j)=\mu_j$ 并线性延拓，定义半内积 $\langle p,q\rangle=L(\bar p q)$。第一组不等式使它半正。若 $\|p\|=0$，由 Cauchy–Schwarz，$L(\bar p r)=0$ 对每个多项式 $r$ 成立，取 $r=X^2p$ 可知 $\|Xp\|=0$。故乘 $X$ 诱导出商空间上的算子 $T$；将商完成为 $E_\mu$，则 $T$ 稠定、对称，且第二组不等式表明它为正。令 $A$ 为其 Friedrichs 扩张，它是正自伴的。取 $[1]$ 关于 $A$ 的谱测度 $\nu$；正性保证其支撑在 $[0,\infty)$。每个 $A^j[1]=[X^j]$ 都有定义，因此 $\int |x|^{2j}\,d\nu=\|[X^j]\|^2<\infty$，且 $\int x^j\,d\nu=\langle[1],A^j[1]\rangle=\mu_j$。这也包括 $[1]=0$ 时的零测度。

---
