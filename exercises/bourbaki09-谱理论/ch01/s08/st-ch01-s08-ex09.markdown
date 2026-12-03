## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为紧拓扑空间，B 为 $\mathcal{C}(\mathrm{X})$ 的一个幺 Banach 子代数（带诱导范数）。X 的每个元素 $x$ 都定义 B 的一个特征标 $\chi_x$。若 $x$ 与 $x'$ 属于 X，则我们记 $x \sim x'$，如果 $\| \chi_x - \chi_{x'} \| \neq 2$。a) 设 $x$ 与 $x'$ 属于 X。若存在 B 中元素的一个序列 $(f_n)$，使得 $\| f_n \| \leqslant 1$、$|f_n(x)|$ 趋于 1，并且 $\liminf_{n \to \infty} |f_n(x) - f_n(x')| > 0$，则 $x\not\sim x'$。（可以假设 $f_n(x)$ 趋于 1。考虑 $g_n = (f_n - \lambda_n)(1 - \lambda_n f_n)^{-1}$，其中 $(\lambda_n)$ 是 $[0,1[$ 中趋于 1 的一个数列。我们有 $\| g_n \| \leqslant 1$。若序列 $(\lambda_n)$ 选得适当，则 $g_n(x)$ 趋于 1 且 $g_n(x')$ 趋于 -1。）

**b)** 设 R 为 B 中元素的实部所成的集合。若 $x \sim x'$，则存在 $c \in ]0,1[$，使得 $f(x) \geqslant cf(x')$ 与 $f(x') \geqslant cf(x)$ 对 R 中每个 $f \geqslant 0$ 成立。（只需得到第一个条件；若它不成立，则存在 R 中的序列 $(f_n)$，满足 $f_n \geqslant 0$、$f_n(x') = 1$，且 $f_n(x)$ 趋于 0；设 $g_n \in B$ 满足 $\mathcal{R}(g_n) = f_n$。则 $e^{-g_n} \in \mathrm{B}$，$\| e^{-g_n} \| \leqslant 1$，$|e^{-g_n(x')}| = 1 / e$，而 $|e^{-g_n(x)}|$ 趋于 1，这与 a) 矛盾。）

**c)** 在 X 上存在正测度 $\alpha$ 与 $\beta$，使得 $f(x)-cf(x')=\alpha(f)$ 与 $f(x')-cf(x)=\beta(f)$ 对 $f\in R$ 成立。令 $\mu_{x}=(1-c^{2})^{-1}(c\beta+\alpha)$，$\mu_{x'}=(1-c^{2})^{-1}(c\alpha+\beta)$，则 $\mu_{x}(f)=f(x)$ 与 $\mu_{x'}(f)=f(x')$ 对所有 $f\in B$ 成立，且 $c\mu_{x}\leqslant\mu_{x'}$，$c\mu_{x'}\leqslant\mu_{x}$。

**d)** 仍设 $x \sim x'$。证明：若 $\mu$ 是 X 上的一个正测度，使得 $\mu(f) = f(x)$ 对所有 $f \in B$ 成立，则存在 X 上的一个正测度 $\mu'$，使得 $\mu'(f) = f(x')$ 对所有 $f \in B$ 成立，且 $c\mu \leqslant \mu'$ 对某个 $c \in]0,1[$ 成立。（沿用 c) 的记号，令 $\mu' = \mu_{x'} - c\mu_x + c\mu$。）

**e)** 关系 $x \sim x'$ 是 X 上的一个等价关系。（利用 d)。）

## 解答

**a)** 将每个 $f_n$ 乘以适当单位复数，使 $f_n(x)=r_n\in[0,1]$ 且 $r_n\to1$。两点的差距下界保持。取 $\lambda_n\uparrow1$（只需趋于 $1$），且 $(1-r_n)/(1-\lambda_n)\to0$。由 Neumann 级数，$g_n=(f_n-\lambda_n)(1-\lambda_n f_n)^{-1}$ 属于 $B$；Möbius 变换保持闭单位盘，故 $\|g_n\|\le1$。在 $x$，$1-g_n(x)=(1+\lambda_n)(1-r_n)/(1-\lambda_n r_n)\to0$。而 $|1-f_n(x')|$ 有正下界，故
$$
g_n(x')+1=\frac{(1-\lambda_n)(1+f_n(x'))}{1-\lambda_n f_n(x')}\to0 .
$$
于是 $|g_n(x)-g_n(x')|\to2$，得到两特征距离为 $2$。

**b)** 若第一个不等式对任何正的 $c$ 都失败，则可将反例归一化为 $f_n\in R$、$f_n\ge0$、$f_n(x')=1$、$f_n(x)\to0$。选 $h_n\in B$ 使 $\operatorname{Re} h_n=f_n$，则 $e^{-h_n}$ 在单位球内，其在 $x$ 的模趋于 $1$，在 $x'$ 的模等于 $e^{-1}$，由 a) 矛盾。交换 $x,x'$ 同理，取两常数的较小者并使其小于 $1$。

**c)** 两差值是 $R$ 上的正实线性泛函，且 $1\in R$。它们的范数等于在 $1$ 处的值 $1-c$，故可用实 Hahn–Banach 等范数延拓到 $C_{\mathbb R}(X)$。延拓仍正：对 $0\le f\le1$，用 $1-f$ 的范数上界即知。由 Riesz 定理得 $\alpha,\beta$。代入题给公式，$\mu_x$ 和 $\mu_{x'}$ 在 $R$ 上分别是评价，故也在 $B$ 上分别表示对应评价（虚部仍属于 $R$）。而 $\mu_{x'}-c\mu_x=\beta$、$\mu_x-c\mu_{x'}=\alpha$，即所需支配。

**d)** $\mu'=(\mu_{x'}-c\mu_x)+c\mu$ 正且在 $B$ 上代表 $x'$，显然支配 $c\mu$。

**e)** 自反与对称显然。若 $x\sim y$、$y\sim z$，从 $x$ 的点评价测度出发两次应用 d)，得到表示 $z$ 的概率测度 $\nu$ 支配某个 $d\delta_x$，其中 $d>0$。写 $\nu=d\delta_x+(1-d)\eta$，余项为归一化正测度（$d=1$ 时直接）。于是对 $\|f\|\le1$，$|f(z)-f(x)|\le2(1-d)<2$，所以 $x\sim z$。

---
