## 题面

**a)** 设 g 为定义在 R 的紧区间 [a, b] 上的一个有限数值函数。称 g 在 I 中的右展集（相应地，左展集）为这样的 $x \in I$ 所成之集：存在 $y \in I$，使 x < y（相应地，x > y）且 $g(x) < g(y)$。证明：若 g 连续，则 g 在 I 中的右（相应地，左）展集在 I 中是开的，并且，若 ] $\alpha, \beta[$ 是该集的一个连通分支 $^{1}$，则 $g(\alpha) = g(\beta)$，且 $g(x) \leqslant g(\alpha)$（对 $\alpha < x < \beta$）。

**b)** 设 $r_1, r_2$ 为使 $0 \leqslant r_1 < r_2$ 的两个实数。设 $g$ 为 I 上的一个递增连续函数；设 $E'$ 为 $g(x) - r_1x$ 在 I 中的左展集，设 $E''$ 为 $g(x) - r_2x$ 在 $E'$ 的每个连通分支的闭包所成各个区间中的右展集的并。若 $\mu$ 为 I 上的 Lebesgue 测度，试利用 a) 证明 $\mu(E'') \leqslant \frac{r_1}{r_2} \mu(E')$。

**c)** 称在点 $x \in I$ 处，有限数值函数 $f$（定义在 $I$ 上）的右上导数与右下导数为下列各数

$$
\begin{array}{l} \mathrm{D} _ {r} ^ {+} f (x) = \operatorname * {l i m s u p} _ {h \to 0,   h > 0} \left(f (x + h) - f (x)\right) / h \\ \mathrm{D} _ {r} ^ {-} f (x) = \operatorname * {l i m i n f} _ {h \to 0,   h > 0} \left(f (x + h) - f (x)\right) / h. \end{array}
$$

类似地，称 $f$ 在点 $x$ 处的左上导数与左下导数为下列各数

$$
\begin{array}{l}\mathrm{D} _ {l} ^ {+} f (x) = \underset {h \rightarrow 0, h <   0} {\lim \sup} \left(f (x + h) - f (x)\right) / h\\\mathrm{D} _ {l} ^ {-} f (x) = \underset {h \rightarrow 0, h <   0} {\lim \inf} \left(f (x + h) - f (x)\right) / h.\end{array}
$$

证明：若 $f$ 连续且递增，则使 $x \in I$ 且 $\mathrm{D}_r^+ f(x) = +\infty$ 的点所成之集与使 $x \in I$ 且 $\mathrm{D}_l^- f(x) < \mathrm{D}_r^+ f(x)$ 的点所成之集对 $\mu$ 的测度为零（对每个有理数 $r > 0$（相应地，对每对有理数 $(r_1, r_2)$，其中 $0 \leqslant r_1 < r_2$），考察使 $x \in I$ 且 $\mathrm{D}_r^+ f(x) > r$ 的点所成之集（相应地，使 $\mathrm{D}_l^- f(x) < r_1$ 与 $\mathrm{D}_r^+ f(x) > r_2$ 同时成立的点），并应用 $b$））。由此推出，对几乎每个 $x \in I$，$f$ 都有一个有限导数（“Lebesgue 定理”）（把前面的结果也应用于 $-f(-x)$）。

## 解答

**(a)** 若 \(g(y)>g(x)\) 且 \(y>x\)，同一个 \(y\) 仍见证足够邻近 \(x\) 的点属于右扩张集，故该集相对开。对一个内开分支 \((\alpha,\beta)\)，两端不在扩张集中，特别是 \(g(x)\le g(\alpha)\) 于 \(x\ge\alpha\)。对内部任一点 \(x\)，在 \([x,b]\) 上取 \(g\) 的一个最大值点 \(y\)。因 \(x\) 属扩张集，\(y>x\) 且 \(g(y)>g(x)\)。此 \(y\) 自己不在扩张集中，故 \(y\ge\beta\)，且 \(g(y)\le g(\beta)\)。由 \(x\downarrow\alpha\) 得 \(g(\alpha)\le g(\beta)\)，所以相等。若分支相对地包含区间左端 \(a\)，同一最大值论证仍给出 \(g(\beta)\ge g(a)\)，只是这里不必相等。左扩张集可反射区间，得到相同的内端结论；在包含右端的分支上有 \(g(\beta)\le g(\alpha)\)。

**(b)** 对 \(E'\) 的任一分支闭包 \([\alpha,\beta]\)，将 (a) 应用于 \(g-r_1x\) 的左扩张集，得 \(g(\beta)-g(\alpha)\le r_1(\beta-\alpha)\)，包括端部的相对开分支。在此区间内，\(g-r_2x\) 的每个右扩张分支闭包 \([u,v]\) 按 (a) 都给出 \(r_2(v-u)\le g(v)-g(u)\)。因为 \(g\) 递增，对一族内部不交区间的这些增量求和至多为 \(g(\beta)-g(\alpha)\)，先对有限组加总即可。故该分支中 \(E''\) 的总长度不超过 \(r_1(\beta-\alpha)/r_2\)。对 \(E'\) 的各分支求和即得题里的估计。

**(c)** 若 \(D_r^+f(x)>r>0\)，则 \(x\) 属 \(f-rx\) 的右扩张集。像上段一样求和各分支，得此集长度至多 \((f(b)-f(a))/r\)。令 \(r\to\infty\)，推出右上导数为无穷的点集零测。

固定有理 \(0\le r_1<r_2\)，令 \(A\) 为 \(D_l^-f<r_1\) 且 \(D_r^+f>r_2\) 的点集。在任一子区间 \(J\) 的内部，对 \(x\in A\)，足够小的负步长中有 \( (f(x+h)-f(x))/h<r_1\)，这意味着 \((f-r_1\,\mathrm{id})(x+h)>(f-r_1\,\mathrm{id})(x)\)。故 \(x\) 在 \(J\) 中的左扩张集内。再在该开分支内部取正的足够小的步长，右上导数条件给出 \(x\) 也落在该分支所用的右扩张集内。由 (b)，
\[
 \mu^*(A\cap\operatorname{int}J)\le (r_1/r_2)|J|.
\]
对任意覆盖 \(A\) 的开区间列，在各区间中用此估计、再取总长度下确界（也可先截到 \(I\) 内，端点无影响），得 \(\mu^*(A)\le(r_1/r_2)\mu^*(A)\)，故为零。对可数有理阈值取并，得 \(D_l^-\ge D_r^+\) 几乎处处。对反射函数 \(-f(-x)\) 重复，得 \(D_r^-\ge D_l^+\) 几乎处处。结合各侧上下导数的内在不等式，四者相等，且由第一段有限，故通常导数几乎处处存在且有限。

---
