## 题面

设 A 为具有近似恒等元的 Banach 代数。用 $\widetilde{\mathsf{A}}$ 表示由 A 添加单位元（记作 1）所得的 Banach 代数。

**a)** 设 $x \in \mathrm{A}$。则 $x$ 属于由 $x$ 生成的闭左理想。

**b)** 对每个 $\varepsilon > 0$ 与 $(x_i)_{i \in \mathrm{I}}$ 中元素的每个有限族 $\mathrm{A}$，存在 $e \in \mathrm{A}$ 使 $\| e \| \leqslant 1$，且对一切 $\| ex_i - x_i \| < \varepsilon$ 有 $i \in \mathrm{I}$。

**c)** 设 $x \in A$、$\varepsilon > 0$ 与 $0 < \gamma \leqslant 1/8$。存在 $\eta > 0$，使得对满足 $e \in A$ 与 $\|e\| \leqslant 1$ 的每个 $\|ex - x\| < \eta$，元素 $\alpha = (1 - \gamma) \cdot 1 + \gamma e$ 在 $\widetilde{A}$ 中可逆，且 $\|x - \alpha^{-1}x\| < \varepsilon$。

**d)** 设 $x \in \mathrm{A}$、$\varepsilon > 0$、$\delta > 0$ 与 $0 < \gamma \leqslant 1/8$。存在 A 中满足下列性质的序列 $(e_n)_{n \geqslant 1}$：

**(i)** 对一切 $\|e_{n}\| < 2$，有 $n \geqslant 1$；

**(ii)** 元素

$$
y _ {n} = \sum_ {k = 1} ^ {n} \gamma (1 - \gamma) ^ {k - 1} e _ {k} + (1 - \gamma) ^ {n} \cdot 1
$$

在 $\widetilde{\mathrm{A}}$ 中（对一切 $n\geqslant 1$）可逆，且

$$
\left\| y _ {n} ^ {- 1} x - y _ {n - 1} ^ {- 1} x \right\| <   \delta 2 ^ {- n} \quad (n \geqslant 2), \quad \left\| y _ {1} ^ {- 1} x - x \right\| <   \delta / 2.
$$

（假设 $(e_{1},\ldots,e_{n})$ 已经定义，考虑元素 $e_{n+1}$（任意，范数 < 2）；注意

$$
y _ {n + 1} = ((1 - \gamma) \cdot 1 + e _ {n + 1}) \left(\sum_ {k = 1} ^ {n} \gamma (1 - \gamma) ^ {k - 1} e _ {k} ^ {\prime} + (1 - \gamma) ^ {n} \cdot 1\right),
$$

其中 $e_k' = ((1 - \gamma) \cdot 1 + e_{n+1})^{-1} e_k$，并确定满足所需条件的 $e_{n+1}$（利用 $\widetilde{\mathsf{A}}$ 的可逆元所成集合是开集、且映射 $a \mapsto a^{-1}$ 连续这些事实）。

**e)** 对每个 $x \in A$，存在 A 中的 y 与 z 使 x = yz（“Cohen 因式分解定理”）。设 $\delta > 0$。可以假设 z 属于由 $x$ 生成的闭左理想，且 $\|y-z\|<\delta$。（考虑如上的序列 $(e_{n})_{n\geqslant1}$，并按之前的方式定义 $y_{n}$；序列 $z_{n}=y_{n}^{-1}x$ 收敛于一个元素 $z\in\mathrm{A}$，且 $z_{n}$ 属于由 $x$ 生成的闭左理想；序列 $(y_{n})$ 收敛于 $y\in\mathrm{A}$，且 $x=yz$。）

## 解答

**a)** 对近似单位元 $(u_i)$，$u_i x\to x$。所以 $x\in\overline{Ax}$，而 $\overline{Ax}$ 正是由 $x$ 生成的闭左理想。

**b)** 对有限个 $x_i$，取近似单位元网的共同足够后面的项，即得 $\|e\|\le1$ 及全部误差界。

**c)** $\alpha=1-\gamma(1-e)$，且 $\|\gamma(1-e)\|\le2\gamma<1$，故 $\alpha$ 可逆且 $\|\alpha^{-1}\|\le(1-2\gamma)^{-1}$。由
$$
\|x-\alpha^{-1}x\|
=\|\alpha^{-1}(\alpha-1)x\|
\le \frac{\gamma}{1-2\gamma}\|ex-x\|
$$
即可选取 $\eta$。

**d)** 令 $\beta=1-\gamma$、$s_n=\sum_{k=1}^n\gamma\beta^{k-1}e_k$，并取 $s_0=0,y_0=1$。已构造 $y_n=s_n+\beta^n1$ 可逆时，从近似单位元中取候选 $e$，令 $\alpha=\beta 1+\gamma e$。正确的分解（印本提示漏了 $\gamma$）为
$$
y_{n+1}=s_n+\beta^n\alpha
=\alpha(\alpha^{-1}s_n+\beta^n1).
$$
由 b)、c) 或 c) 的估计，可使 $\alpha^{-1}s_n$ 与 $s_n$、$\alpha^{-1}x$ 与 $x$ 同时任意接近。因为可逆集开且取逆连续，括号内可逆，并可使
$$
(\alpha^{-1}s_n+\beta^n1)^{-1}\alpha^{-1}x
$$
与 $y_n^{-1}x$ 的距离小于 $\delta\,2^{-n-1}$。令 $e_{n+1}=e$，则 $y_{n+1}$ 可逆、该元素正是 $y_{n+1}^{-1}x$，且 $\|e\|\le1<2$。从 $n=0$ 递推给出全部界。

**e)** $y_n$ 按范数收敛到 $y=\sum_{k\ge1}\gamma\beta^{k-1}e_k\in A$。又 d) 使 $z_n=y_n^{-1}x$ 为 Cauchy，给出 $z\in A$ 且 $\|z-x\|<\delta$；每个 $z_n$ 属于 $\overline{Ax}$，因为 $y_n^{-1}\in\widetilde A$ 且 a) 给出 $x\in\overline{Ax}$。故 $z$ 也属于该闭理想。由 $y_nz_n=x$ 取极限，得 $yz=x$。

印本的附加结论 $\|y-z\|<\delta$ 应改为 $\|x-z\|<\delta$。原附加结论甚至在 $C(\mathbb T)$ 中不成立：取 $x(\zeta)=\zeta$，则任何分解 $yz=x$ 都使 $y,z$ 处处非零。若 $\|y-z\|_\infty<1$，当两值方向相反时，由 $|yz|=1$ 会有 $|y-z|=|y|+|z|\ge2$，矛盾。故连接 $y,z$ 的直线同伦始终非零，两者绕数相同；于是乘积绕数为偶数，而 $x$ 的绕数为 $1$。

---
