## 题面

设 G 为局部紧群，连续地从左边作用在一个波兰局部紧空间 T 中。设 β 是 G 上的一个左 Haar 测度，ν 是 T 上一个拟不变正测度，χ(s,x) 是 G × T 上一个 >0 的函数，满足 Ch. VII, §1 的 Exer. 13 的条件。

对 $f \in \mathrm{L}^p(\mathrm{T}, \nu)$ （ $1 \leqslant p < +\infty$ ），令

$$
\left(\gamma_ {\chi , p} (s) f\right) (x) = \chi (s ^ {- 1}, x) ^ {1 / p} f (s ^ {- 1} x).
$$

**a)** 证明对每个 $s \in G$ ，$\pmb{\gamma}_{\chi,p}(s)$ 是 $L^p(T, \nu)$ 的一个等距自同态。证明映射 $s \mapsto \pmb{\gamma}_{\chi,p}(s)$ 是 $G$ 在 $L^p(T, \nu)$ 中的一个线性表示（按 §2, No. 5 的方式论证）。

**b)** 设 $f \in \mathcal{L}^p(\mathbf{T}, \nu)$ ，并设 $h \in \mathcal{K}(\mathbf{G})$ 。证明函数

$$
(x, s) \mapsto f (s ^ {- 1} x) h (s) \chi (s ^ {- 1}, x) ^ {1 / p}
$$

是 $p$ 次方可积的（对 $\beta \otimes \nu$ ）（先从 $p = 1$ 的情形开始，并利用 §4, No. 1 的引理 1）。证明：若 $q$ 是与 $p$ 共轭的指数，且 $g \in \mathcal{L}^q(\mathrm{T}, \nu)$ ，则 $f(s^{-1}x)h(s)g(x)\chi(s^{-1},x)^{1/p}$ 对 $\beta\otimes\nu$ 可积（把 $h$ 写成 $h_1h_2$ 的形式，其中 $h_1,h_2$ 属于 $\mathcal{K}(\mathrm{G})$ ）。然后由 Lebesgue-Fubini 定理推出：对 $f\in\mathrm{L}^{p}(\mathrm{T},\nu)$ 与 $g\in\mathrm{L}^{q}(\mathrm{T},\nu)$ ，函数

$$
s \mapsto \int g (x) (\gamma_ {\chi , p} (s) f) (x) d \nu (x)
$$

是 $\beta$ -可测的。

**c)** 试利用 §4, No. 6 的 Prop. 18 的推论 2 以及 Ch. VI, §3, No. 1 的引理 1 证明：表示 $s \mapsto \gamma_{\chi,p}(s)$ （G 在 $L^p(T, \nu)$ 中的）对 $1 \leqslant p < +\infty$ 是连续的。

**d)** 此外假设对每个 $s \in G$ ，函数 $x \mapsto \chi(s^{-1}, x)$ 有界。对 $f \in L^{p}(T, \nu)$ ，令

$$
\left(\gamma_ {\chi} (s) f\right) (x) = \chi (s ^ {- 1}, x) f (s ^ {- 1} x).
$$

证明 $s \mapsto \gamma_{\chi}(s)$ 是 $G$ 在 $L^p(T, \nu)$ 中的一个连续表示（$1 \leqslant p < +\infty$ ）。（如同 §2, No. 5 的命题 9 的证明中那样，先证明 $s \mapsto \gamma_{\chi}(s)$ 是 $G$ 的一个表示，以 $L^p(T, \nu)$ 的自同态为值。然后注意：若 $f \in L^p(T, \nu)$ 且 $h \in \mathcal{K}(G)$ ，则 §4, No. 1 的引理 1 表明 $h(s)f(s^{-1}x)\chi(s^{-1}, x)$ 是 $p$ 次方可积的（对 $\beta \otimes \nu$ ）。证明的结尾与 c) 相同。）

## 解答

记 $D(s,x)=\chi(s^{-1},x)$，则 $s_*\nu=D(s,\cdot)\nu$，并且对各固定 $s,t$ 有 $D(st,x)=D(s,x)D(t,s^{-1}x)$ 几乎处处。

**a)** 换元给出
$$
\int D(s,x)|f(s^{-1}x)|^p\,d\nu(x)=\int |f(y)|^p\,d\nu(y).
$$
拟不变性使算子良定义于等价类上。密度恒等式给出表示律，逆为参数 $s^{-1}$ 所给的算子，故是满射等距表示。

**b)** 对乘积测度而言，$(s,x)\mapsto(s,sx)$ 的推前密度是 $D(s,x)$，故复合 $f(s^{-1}x)$ 保持可测性。再由上式和 Fubini，
$$
\iint |h(s)|^p D(s,x)|f(s^{-1}x)|^p\,d\nu(x)d\beta(s)
=\|h\|_p^p\|f\|_p^p.
$$
在 $p=1$ 时，若再乘 $g(x)$，外部因子有本性范数上界 $\|g\|_\infty$。对 $p>1$，将 $h=h_1h_2$，其中 $h_2$ 是在 $\operatorname{supp}h$ 上为一的紧支承截断函数。则对 $h_1(s)D(s,x)^{1/p}f(s^{-1}x)$ 与 $h_2(s)g(x)$ 用乘积空间上的 Hölder 不等式，得可积性。Fubini 给出乘以 $h$ 后的系数可测，取任一紧集上的 $h=1$ 即得系数局部 $\beta$ 可测。

**c)** 用如下可测表示论证。$E=L^p(T,\nu)$ 可分，因为波兰局部紧 $T$ 的紧支承连续函数有按紧支集取的可数稠密测试族。可分 Banach 空间有可数个连续线性形式判定范数：在单位球的可数稠密向量上选近于取范数的泛函。故若表示的所有线性系数可测，则每个轨道关于范数距离可测，且通过在单位球的可数稠密集上取上确界，$s\mapsto\|U(s)\|$ 也可测。

在一个正测度紧邻域中，选正测度可测集 $A$，使 $\|U(s)\|,\|U(s^{-1})\|\le M$ 对 $s\in A$ 成立（用可数个水平集充满该邻域）。对固定 $v\in E$ 和 $\epsilon>0$，可再把 $A$ 缩至仍有正测度，使 $U(A)v$ 位于直径小于 $\epsilon/M$ 的一个范数球中，这是可分性的结果。于是对 $s,t\in A$，
$$
\|U(t^{-1}s)v-v\|\le M\|U(s)v-U(t)v\|<\epsilon.
$$
由 Steinhaus 定理，$A^{-1}A$ 是单位邻域的超集，故轨道连续。最初的 $A$ 同时给出在其差集上的算子范数上界 $M^2$，结合轨道连续性即有联合连续性。将 **b)** 的系数可测性应用于此论证，即得所求。

**d)** 由换元，对固定 $s$，
$$
\|D(s,\cdot)f(s^{-1}\cdot)\|_p
\le \|D(s,\cdot)\|_\infty^{1-1/p}\|f\|_p.
$$
故这些算子有界，密度恒等式给表示律。先把系数中的 $D$ 截断为 $\min(D,N)$。该核乘 $h(s)f(s^{-1}x)g(x)$ 后可积：对 $p>1$，$\min(D,N)\le N^{1-1/p}D^{1/p}$，由 **b)**；对 $p=1$ 直接用 **b)**。于是 Fubini 给截断系数可测。对每个固定 $s$，原系数的积分绝对收敛，由支配收敛得其为截断系数的点态极限，故可测。再应用 **c)** 中的论证即得连续性，并因此也可对每个紧支承 $h$ 断言 $h(s)D(s,x)f(s^{-1}x)$ 为乘积 $p$ 次可积，因为算子范数在 $\operatorname{supp}h$ 上有界。

---
