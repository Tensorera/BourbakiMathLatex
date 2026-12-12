## 题面

**第 2 题** ¶

设 V 是 R 上的一个有限维实希尔伯特空间。给 V 上的多项式空间 $\mathbf{S}(\mathrm{V}^{*})$ 赋以《拓扑向量空间》第 V 章，§3，节 3，公式 (13) 与 (14) 所定义的内积（参见~习题 1）。用 $\gamma$ 表示 V 上的典则高斯测度（《积分》第 IX 章，§6，节 4 至 6）；于是，若 $(x_{i})_{1\leq i\leq n}$ 是 $V^{*}$ 的一个标准正交基，则有 $d\gamma(x)=(2\pi)^{-n/2}e^{-(x|x)/2}dx_{1}\ldots dx_{n}$。

**a)** 设 $q$ 是 $\mathbf{S}^2(\mathrm{V})$ 中定义 $\mathrm{V}^*$ 上内积的元素，并设 $\Delta: \mathbf{S}(\mathrm{V}^*) \to \mathbf{S}(\mathrm{V}^*)$ 是由与 $q$ 作内积所给出的算子（《代数》第 III 章，§11，节 9）。证明对每个标准正交基 $(x_i)_{1 \leq i \leq n}$（$\mathrm{V}^*$ 的）以及每个多项式 $\mathrm{P} \in \mathbf{S}(\mathrm{V}^*)$，有 $\Delta(\mathrm{P}) = \frac{1}{2} \sum_{i=1}^{n} \frac{\partial^2\mathrm{P}}{\partial x_i^2}$。b) 对 $\mathrm{P} \in \mathbf{S}(\mathrm{V}^*)$，置 $\mathrm{P}^* = \mathrm{P} * \gamma$，使得 $\mathrm{P}^*(x) = \int_{\mathrm{V}} \mathrm{P}(x - y) d\gamma(y)$（对 $x \in \mathrm{V}$）。证明等式 $\mathrm{P}^* = \sum_{n=1}^{\infty} \frac{\Delta^n(\mathrm{P})}{n!} = e^{\Delta}(\mathrm{P})$。

（化归为对函数 $x \mapsto e^{i(x|u)}$（$u \in \mathrm{V}$）证明类似的公式。）

**c)** 证明公式 $\int\overline{\mathrm{P}^{*}(ix)}\mathrm{Q}^{*}(ix)d\gamma(x)=(\mathrm{P}|\mathrm{Q})$（对 $\mathbf{S}(\mathrm{V}^{*})$ 中的 P 与 Q，后者等同于 $\mathbf{S}_{\mathbf{C}}((\mathrm{V}\otimes\mathbf{C})^{*})$ 的一个子空间）。

$d)$ 若 $\mathrm{P}$ 是 $\mathrm{V}$ 上的一个齐次多项式且 $\Delta (\mathrm{P}) = 0$，则 $\int_{\mathrm{V}}\mathrm{P}(x)^2 d\gamma (x) = (\mathrm{P}|\mathrm{P})$。

**e)** 设 W 是 V 的一个由反射生成的有限自同构群；用 H 表示 W 中反射组成的集合。对 $h \in H$，设 $e_{h} \in V$ 与 $f_{h} \in V^{*}$ 满足 $h(x) = x + f_{h}(x)e_{h}$。证明多项式 $P = \prod_{h \in H} f_{h}$ 满足 $\Delta(P) = 0$（利用第 V 章，§5，节 4，命题 5）。

## 解答

**a)** 设 $e_i$ 为 $x_i$ 的对偶基。与度二度量张量收缩时，在每个单项式的线性因子中选一个无序对，并以该对在度量下的配对为系数，保留未被选的因子。这是《代数》第 III 章 §11 节 9 的对称收缩在度二的公式。在正交坐标，对 $x^a$ 的结果为 $\sum_i\binom{a_i}{2}x^{a-2e_i}$，即 $\Delta=\frac12\sum_i\partial_{x_i}^2$。

**b)** 对形式参数 $u\in V^*$，高斯矩母函数给出
$$
\int e^{\langle u,x-y\rangle}\,d\gamma(y)
=e^{\|u\|^2/2}e^{\langle u,x\rangle}
=e^\Delta e^{\langle u,x\rangle}.
$$
逐个比较 $u$ 的多项式系数即可，因对高斯积分所有矩存在，亦可在 $u=0$ 下微分验证。因此
$$
P^*=e^\Delta P=\sum_{k=0}^{\infty}\frac{\Delta^k P}{k!}.
$$
和在多项式上实际有限。原题从 $k=1$ 开始漏了 $P$，取 $P=1$ 即见缺项。

**c)** 取两个实形式参数 $a,b$ 并用 b)。两个经高斯卷积的指数在 $ix$ 上作所给 Hermite 内积，其积分为
$$
e^{(\|a\|^2+\|b\|^2)/2}\int e^{i\langle b-a,x\rangle}\,d\gamma(x)
=e^{(a|b)}.
$$
另一方面，用题给的多项式内积对两个形式指数取内积也得到 $e^{(a|b)}$：不同次数正交，且 $(a^j|b^j)=j!(a|b)^j$。比较 $a,b$ 的各个系数得到 c)。

**d)** 若 $\Delta P=0$，由 b) 有 $P^*=P$。设次数为 $j$，则 $P(ix)=i^jP(x)$，故将 c) 用于 $Q=P$ 就得到公式。

**e)** 设所用内积在 $W$ 下不变。$P$ 是反不变量：各反射置换其线性因子的零超平面，且在自身超平面两侧变号，所以对每个生成反射 $s$ 有 $sP=-P$。例如在其镜面上取不落到其他镜面的点，比值 $sP/P$ 是常数，在该点横穿镜面时趋于 $-1$。任一反不变量也逐一被各镜面的定义式整除，因此若非零，其次数至少是 $\deg P$。而 $\Delta$ 与 $W$ 交换，所以 $\Delta P$ 是次数 $\deg P-2$ 的反不变量，只能为零。

若“自同构”仅指线性自同构，则须补充度量的 $W$-不变性（可通过有限群平均取得）。例如在标准欧氏平面，$h_1(x,y)=(-x+2y,y)$ 和 $h_2=-h_1$ 生成四元反射群，其两镜面为 $x=y$ 和 $y=0$。取 $P=y(x-y)$，则欧氏 $\Delta P=-1$。

---
