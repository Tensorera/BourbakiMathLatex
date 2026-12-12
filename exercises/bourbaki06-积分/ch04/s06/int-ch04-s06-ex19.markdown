## 题面

设 $f$ 是数值函数 $\geqslant 0$，定义在空间 $\mathbf{R}_+^* = ]0, +\infty[$ 中，且关于 Lebesgue 测度 $p$ 次可积 $(1 < p < +\infty)$。令 $F(x) = \int_0^x f(t) dt$（对一切 $x > 0$）。

**a)** 证明当 $x$ 趋于 0 或 $+\infty$ 时，$F(x) = o(x^{(p - 1) / p})$（利用 Hölder 不等式）。

**b)** 证明函数 $\mathrm{F}(x)/x$ 在 $R_{+}^{*}$ 中 p 次可积，且

$$
\int_ {0} ^ {+ \infty} \left(\frac {\mathrm{F} (x)}{x}\right) ^ {p} d x \leqslant \left(\frac {p}{p - 1}\right) ^ {p} \int_ {0} ^ {+ \infty} (f (x)) ^ {p} d x
$$

（Hardy 不等式。）（先考虑 $f \in \mathcal{K}(\mathbf{R}_+^*)$ 的情形；对每个紧区间 $[a, b] \subset \mathbf{R}_+^*$，给出积分

$$
\int_ {a} ^ {b} \left(\frac {\mathrm{F} (t)}{t}\right) ^ {p} d t
$$

的上界估计，方法是用分部积分并利用 Hölder 不等式。）

## 解答

**a)** 记 $p'=p/(p-1)$。由 Hölder，
$$
F(x)\le x^{1/p'}\left(\int_0^x f^p\right)^{1/p}=o(x^{1/p'})
\qquad (x\downarrow0).
$$
对 $x>A>0$，同样有 $F(x)\le F(A)+x^{1/p'}(\int_A^\infty f^p)^{1/p}$。除以 $x^{1/p'}$ 后先令 $x\to\infty$，再令 $A\to\infty$，即得另一端。

**b)** 先设 $f$ 在某个 $0$ 的邻域中为零，取 $a>0$ 使 $F(a)=0$ 且 $F$ 在 $]0,a]$ 为零。由于 $F$ 局部绝对连续且 $F'=f$，分部积分给出
$$
\begin{aligned}
I_{a,b}:=\int_a^b F(x)^p x^{-p}\,dx
&=-\frac{F(b)^p b^{1-p}}{p-1}
 +\frac{p}{p-1}\int_a^b (F(x)/x)^{p-1}f(x)\,dx\\
&\le\frac{p}{p-1} I_{a,b}^{(p-1)/p}\|f\|_p .
\end{aligned}
$$
$[a,b]$ 上的各积分有限。$I_{a,b}>0$ 时可除以所示幂，$I_{a,b}=0$ 时结论直接成立。令 $b\to\infty$ 得该情形的不等式。最后用 $f_n=f\mathbf1_{[1/n,n]}$，从 $f_n\uparrow f$ 与 $F_n\uparrow F$ 按单调收敛取极限，即证一般情形。

---
