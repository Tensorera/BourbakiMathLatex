## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换 Banach 代数，D 为 A 到 A 中的一个连续导子，即 A 到 A 中的连续线性映射，使得对 $\mathrm{D}(ab)=(\mathrm{Da})b+a(\mathrm{Db})$ 有 $a,b\in A$。

**a)** 对每个 $\chi \in \mathsf{X}'(\mathbf{A})$ 与每个 $\lambda \in \mathbf{C}$，级数

$$
\varphi_ {\lambda} (a) = \sum_ {n = 0} ^ {\infty} \frac {\lambda^ {n}}{n !} \chi (\mathrm{D} ^ {n} (a))
$$

收敛；$\lambda \mapsto \varphi_{\lambda}(a)$ 是整函数，而 $a \mapsto \varphi_{\lambda}(a)$ 是 A 的一个特征标。

**b)** 数 $\varphi_{\lambda}(a)$ 与 $\lambda$ 无关。（注意由 $|\varphi_{\lambda}(a)| \leqslant \|a\|$) 有 $a$。）由此得 $\chi(\mathrm{D}(a)) = 0$。

**c)** D 的像含于 A 的根之中。由此给出 I，第 162 页习题 31 的断言 f) 的一个新证明。

## 解答

a) 有界导子 $D$ 的指数 $e^{\lambda D}$ 在算子范数中绝对收敛，随 $\lambda$ 全纯。由 $D^n(ab)=\sum_{j=0}^n\binom nj(D^ja)(D^{n-j}b)$，指数保持乘法，且逆为 $e^{-\lambda D}$。故 $\varphi_\lambda=\chi\circ e^{\lambda D}$ 是特征标（若 $\chi=0$ 则为零同态）。

b) 特征标的谱估计使此整函数的模不超过 $\|a\|$，Liouville 定理使它常值。对 $\lambda=0$ 求导得 $\chi(Da)=0$。c) 根是所有特征核之交，故含像。若在任一含幺 Banach 代数有 $[x,y]=1$，则限制 $D=[x,\cdot]$ 到 $y$ 生成的闭含幺交换代数，也是有界导子（在多项式上为形式求导，再延拓）。但它把 $y$ 送到 1，而单位不属该交换代数的根，矛盾。

---
