## 题面

**a)** 设 X 为紧空间，H 为乘积空间 $\mathbf{R}^{\mathrm{X}}$ 中由 X 上连续函数组成的凸子集。假设 H 中非空凸闭子集的每个递减序列都有非空的交。证明闭包 $\overline{\mathrm{H}}$ （H 在 $\mathbf{R}^{\mathrm{X}}$ 中的）是紧的且由 X 上的连续函数组成。（用反证法：考虑一个不连续的函数 $u \in \overline{\mathrm{H}}$ ；证明此时将存在一点 $a \in \mathrm{X}$ 、一个数 $\delta > 0$ 、X 的点的一个序列 $(x_{n})$ 以及 H 中函数的一个序列 $(f_{m})$ ，使得：

$1^{\circ}\left|u(x_{n}) - u(a)\right|\geqslant \delta$ 对所有 $n;2^{\circ}\left|f_{m}(x_{n}) - f_{m}(a)\right|\leqslant \frac{\delta}{8}$ 对于 $m\leqslant n;3^{\circ}\left|u(x_{n}) - f_{m}(x_{n})\right|\leqslant \frac{\delta}{8}$ 以及

$\left|u(a) - f_m(a)\right| \leqslant \frac{\delta}{8}$ 对 $m \geqslant n + 1$ 成立。设 $b$ 为序列 $(x_n)$ 的一个极限点，并设 $f$ 为属于诸 $\mathbf{A}_m$ 之交的一个函数，其中 $\mathbf{A}_m$ 是 $\mathbf{H}$ 中由所有 $f_k$（$k \geqslant m$）组成的集合的闭凸包。

**b)** 设 E 为分离且拟完备的局部凸空间，$E'$ 为其对偶。设 H 为 E 的凸子集，使得 H 的非空闭凸子集的每个递减序列都有非空的交；证明 H 在 E 中对拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 相对紧。（归结为 E 完备的情形；把 E 看作嵌入于 $E'^{*}$ ，并利用 a) 以及 III, p. 21, 推论 1。）

## 解答

**(a)** 先证 $H$ 的逐点有界性。若某点 $t$ 上的取值向上无界，则 $H\cap\{f:f(t)\ge n\}$ 是非空相对闭凸集的递减列且交空，矛盾；向下同理。于是 $H$ 的点态闭包是有界标量闭区间乘积的闭子集，所以紧。

设其中有函数 $u$ 在 $a$ 不连续。可固定 $\delta>0$ 与差的符号，使 $a$ 的任意邻域中有 $x$ 满足 $u(x)-u(a)\ge\delta$，或者全程用相反符号。以下取前者。先取 $f_1\in H$ 在 $a$ 与 $u$ 相差至多 $\delta/8$；选定 $f_1,\ldots,f_n$ 后，用它们在 $a$ 的连续性，选 $x_n$ 使 $u(x_n)-u(a)\ge\delta$ 且 $|f_m(x_n)-f_m(a)|\le\delta/8$ 对 $m\le n$ 成立。再由 $u\in\overline H$，选 $f_{n+1}\in H$ 在 $a,x_1,\ldots,x_n$ 上均与 $u$ 相差至多 $\delta/8$。

由紧性取 $(x_n)$ 的一个聚点 $b$。对每个固定 $m$，$|f_m(b)-f_m(a)|\le\delta/8$，由 $f_m$ 连续和足够后的 $x_n$ 的估计得到。按假设，存在 $f\in H$ 属于所有尾族 $\{f_k:k\ge m\}$ 在 $H$ 中的闭凸包。因这些点态不等式的闭凸性，有 $|f(b)-f(a)|\le\delta/8$。另一方面，对固定 $n$，所有 $k\ge n+1$ 满足 $f_k(x_n)-f_k(a)\ge3\delta/4$，故 $f(x_n)-f(a)\ge3\delta/4$。由 $f$ 连续，在聚点 $b$ 也得到这个下界，矛盾。所以闭包中每个函数连续。

**(b)** 对每个 $u\in E'$，以闭半空间与 $H$ 相交的递减列检验，如 (a) 可知 $u$ 在 $H$ 上有界。故 $H$ 弱有界，亦为原拓扑有界。把 $H$ 以求值嵌入 $E'^{*}$ 并取点态闭包 $D$。由逐坐标有界性，$D$ 紧，且元素仍为线性型，因为线性关系在乘积中闭。

任取等度连续对偶集 $K$，可将其放大为弱星紧的某个零邻域极集。$H$ 在 $K$ 上的求值函数族满足 (a) 的交性质：将相对点态闭凸子集沿求值映射拉回 $H$，得到相对闭凸子集，而且非空性及递减性保持。故 (a) 得 $D$ 中每个代数线性型在 $K$ 上弱星连续。按第三章完备化定理，$D\subset\widehat E$。

最后，$H$ 的原闭绝对凸包 $C$ 有界、闭，按拟完备性是完备的，故在 $\widehat E$ 中闭。作为凸集，它在 $\sigma(\widehat E,E')$ 中同样闭。$D$ 是 $H$ 的代数点态闭包，又已在 $\widehat E$ 中，因此 $D\subset C\subset E$。所以 $H$ 在 $E$ 中的弱闭包紧。

---
