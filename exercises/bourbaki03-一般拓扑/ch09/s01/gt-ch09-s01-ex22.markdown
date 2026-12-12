## 题面

设 X 是豪斯多夫一致空间，Y 是 X 的闭子集，f 是 Y 上有界的一致连续实值函数。证明 f 有一个扩张 $\overline{f}$ 到 X 上，它在 X 上有界且一致连续。[我们可以假设 $f(Y) \subset [0, 1]$ 。对每个二进数 $r = k/2^{n} \in [0, 1]$ ，设 $A(r)$ 是由所有 $x \in Y$ （满足 $f(x) \leqslant r$ ）组成的集，并设 $B(r) = A(r) \cup (X - Y)$ 。用归纳法 * （按 § 4 第 1 号定理 1 的证明方式） * 定义一个开集 $U(r)$ （对每个二进数 $r \in [0, 1]$ ），使得：只要 r 与 $r'$ 是两个二进数且 $r < r'$ ，就存在 X 的一致结构的一个围域 V，使得

$$
\mathbf {V} (\mathbf {A} (r)) \subset \mathbf {U} (r ^ {\prime}), \quad \mathbf {V} (\mathbf {U} (r)) \subset \mathbf {U} (r ^ {\prime}), \quad \mathbf {V} (\mathbf {U} (r)) \subset \mathbf {B} (r ^ {\prime}).
$$

然后定义 $\overline{f}(x)$ 为诸二进数 $r$ ——满足 $x \in \mathrm{U}(r).]$ 者——的下确界。

## 解答

可设 $Y\ne\varnothing$ 且 $0\le f\le1$。对每个 $n\ge1$ 选 $X$ 的围域 $V_n$，使 $(y,z)\in V_n\cap(Y\times Y)$ 蕴含 $|f(y)-f(z)|\le2^{-n}$。以 $X$ 的生成伪度量族取有限个的缩放最大值并截断，可选有界一致连续伪度量 $d_n\le1$ 使 $\{d_n<1\}\subset V_n$。令 $d=\sum_{n\ge1}2^{-n}d_n$，它是一致连续伪度量，且 $d(y,z)<2^{-n}$ 蕴含 $d_n(y,z)<1$。所以对所有 $y,z\in Y$，
\[
|f(y)-f(z)|\le 2^{-n}+2^n d(y,z).
\]
令 $\omega(t)=\inf_{n\ge1}(2^{-n}+2^n t)$。它非负、递增且凹，并在零点连续、$\omega(0)=0$。由凹性，$s,t\ge0$ 时 $\omega(s)+\omega(t)\ge\omega(s+t)$（分别以 $s/(s+t)$、$t/(s+t)$ 取凹组合）。故 $\omega\circ d$ 是伪度量，且 $|f(y)-f(z)|\le\omega(d(y,z))$。

令 $F(x)=\inf_{y\in Y}(f(y)+\omega(d(x,y)))$。三角不等式给出 $|F(x)-F(x')|\le\omega(d(x,x'))$，且对 $x\in Y$，上述控制式及取 $y=x$ 表明 $F(x)=f(x)$。最后将 $F$ 截断在 $[0,1]$ 内，即得有界一致连续扩张。若 $Y$ 为空，取常值扩张。

---
