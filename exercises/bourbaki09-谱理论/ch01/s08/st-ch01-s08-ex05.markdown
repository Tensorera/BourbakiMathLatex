## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 A 为从 [0,1] 到 C 的、在 [0,1] 上具有直到 n 阶连续导数的函数所成的 Banach 代数（I，第 18 页，例 4）。设 $\omega \in [0,1] = \mathsf{X}(\mathsf{A})$。

**a)** A 中使 $V(I) = \{\omega\}$ 成立的最小闭理想 I 是由这样的那些 $f \in A$ 组成的集合：$f, f', \ldots, f^{(n)}$ 在 $\omega$ 处皆为 0。（利用 I，第 94 页，命题 5。）

**b)** 若 $g \in A$，其典范像在 A/I 中的范数等于

$$
\sum_ {k = 0} ^ {n} \frac {| g ^ {(k)} (\omega) |}{k !}.
$$

**c)** 代数 A/I 同构于 $\mathbf{C}[\mathrm{X}]/(\mathrm{X}^{n+1})$；A 中包含 I 的唯一极大理想是诸 $f \in A$ 中使 $f(\omega) = 0$ 者所成的集合。

## 解答

**a)** 由正则性及无根性，I 第 91–92 页命题 4 给出壳为 $\{\omega\}$ 的最小理想是所有在 $\omega$ 的邻域内恒零的函数组成的理想 $J$。故最小闭理想是 $\overline J$。各阶在 $\omega$ 的导数评价连续，故 $\overline J$ 只含 jet 为零的函数。反之，若 $f^{(k)}(\omega)=0$ 对 $0\le k\le n$ 成立，则由迭代积分与连续性，有 $f^{(k)}(t)=o(|t-\omega|^{n-k})$，当 $t\to\omega$。把 $f$ 乘以光滑截断 $\theta((t-\omega)/\varepsilon)$，其中 $\theta$ 在 $0$ 附近为 $0$、在 $|s|\ge2$ 时为 $1$。乘积属于 $J$。由 Leibniz 公式，在 $|t-\omega|\le2\varepsilon$ 内，误差的 $k$ 阶导数各项为 $o(\varepsilon^{n-k})$；外面误差为零。故在 $C^n$ 范数下趋于 $f$，得到所述理想。

**b)** 按所引范数 $\|f\|=\sum_{k=0}^n\|f^{(k)}\|_\infty/k!$，右端总是商范数的下界，但一般不是等号。取 $n\ge2,\omega=0,g(t)=t$。任何同类代表 $f$ 都有 $f(0)=0,f'(0)=1$，且
$$
|f(1)|\ge1-\frac12\|f''\|_\infty.
$$
因此 $\|f\|\ge |f(1)|+\|f'\|_\infty+\tfrac12\|f''\|_\infty\ge2$。$f(t)=t$ 取得 $2$，而印本右端是 $1$。若 $n=0$，用常函数得到等号；若 $n=1$，可令代表的导数为 $g'(\omega)$ 乘以在 $\omega$ 取 $1$、支撑任意小的 $[0,1]$ 值截断，再固定函数在 $\omega$ 的值为 $g(\omega)$。函数的一致范数趋于 $|g(\omega)|$，导数范数为 $|g'(\omega)|$，故这两阶时公式确实成立。

**c)** 映射 $f\mapsto \sum_{k=0}^n f^{(k)}(\omega)X^k/k!$ 到截断多项式代数是乘法态射（由 Leibniz 公式），满射（取 Taylor 多项式），且核即 $I$。在商中 $(X)$ 是唯一极大理想，因为它幂零，且商去它得到 $\mathbb C$。拉回便是 $f(\omega)=0$ 所成的唯一极大理想。

---
