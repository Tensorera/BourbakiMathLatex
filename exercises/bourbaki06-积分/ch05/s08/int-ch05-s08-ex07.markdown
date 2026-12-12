## 题面

**a)** 设 T, T′ 为两个局部紧空间；假设 T′ 具有可数基。设 μ 为 T 上的正测度，μ′ 为 T′ 上的正测度。设 f 为定义在 T × T′ 上的数值函数 ≥0，在 T × T′ 的每个紧子集上有界，且满足：$1^{\circ}$ 对几乎每个 $t \in \mathrm{T}$，函数 $t' \mapsto f(t, t')$ 是 $\mu'$ -可测的；$2^{\circ}$ 对每个函数 $h \in \mathcal{K}(\mathrm{T}')$，函数

$$
t \mapsto \int f (t, t ^ {\prime}) h (t ^ {\prime}) d \mu^ {\prime} (t ^ {\prime}),
$$

几乎处处有定义，是 $\mu$ -可测的。证明在这些条件下，存在一个函数 $g$（关于 $\mu \otimes \mu'$ 可测），使对每个 $t \in \mathrm{T}$，有 $f(t, t') = g(t, t')$，但一个 $\mu'$ -可忽略集 $\mathrm{A}_t$（依赖于 $t$）中的点除外。（证明：对每个函数 $\varphi \in \mathcal{K}(\mathrm{T} \times \mathrm{T}')$，函数 $t' \mapsto f(t, t')\varphi(t, t')$ 是 $\mu'$ -可积的（对几乎每个 $t \in \mathrm{T}$），且函数 $t \mapsto \int f(t, t')\varphi(t, t') d\mu'(t')$ 几乎处处有定义，是 $\mu$ -可积的；这里要用 Ch. III, §4, No. 1 的引理 1。其次注意，$\varphi \mapsto \int d\mu(t) \int f(t, t')\varphi(t, t') d\mu'(t')$ 是 $\mathrm{T} \times \mathrm{T}'$ 上以 $\mu \otimes \mu'$ 为基的正测度，应用 Lebesgue-Nikodym 定理；最后利用 $\mathcal{K}(\mathrm{T}')$ 中存在可数稠密集这一事实。）

**b)** 再设 T 可度量化。证明若满足：$1^{\circ}$ 对几乎每个 $t' \in T'$，函数 $t \mapsto f(t, t')$ 是 $\mu$ -可测的；$2^{\circ}$ 对几乎每个 $t \in T$，函数 $t' \mapsto f(t, t')$（关于 $\mu'$）几乎处处连续，则 a) 的条件成立。（利用 Ch. IV, §5 习题 13。）

**c)** 取 $\mathrm{T} = \mathrm{T}' = [0,1]$。承认连续统假设（S, Ch. III, §6, No. 4），设 $x \prec y$ 为 $\mathrm{T}$ 上的一个良序关系，它没有最大元，且对每个 $x \in \mathrm{T}$，使 $z \prec x$ 的 z 所成之集可数。若取 $\mu = \mu'$ 为 Lebesgue 测度，证明特征函数 $f$（即偶 $(t, t')$ 中使 $t \prec t'$ 的偶所成之集的特征函数）满足 $a$)，但 $\int f(t, t') d\mu(t) = 0$（对每个 $t' \in \mathrm{T}'$），而 $\int f(t, t') d\mu'(t') = 1$（对每个 $t \in \mathrm{T}$）。

## 解答

**a)** 题面的假设只保证几乎每个 $t$ 的截面可测，结论中“每个 $t$”需改为“几乎每个 $t$”，或额外假设每一截面可测。反例取两单位区间及 Lebesgue 测度，任选 $t_0$ 和不可测集 $V$，令 $f=\mathbf1_{\{t_0\}\times V}$，它确实满足两条假设。若要求在一个给定的坏 $t_0$ 截面也相等，单靠乘积可测性其实仍可在 $\{t_0\}\times T'$ 上任意修改；下面给出这种情形的补定义，从而证明题面原来的结论。

先对 $\varphi\in\mathcal K(T\times T')$ 定义
\[
R(\varphi)=\int_T\left(\int_{T'} f(t,t')\varphi(t,t')\,d\mu'(t')\right)d\mu(t).
\]
在两个固定紧邻域的乘积内，有限个张量的和一致逼近 $\varphi$，且可用两紧支集截断函数保证逼近函数也支持于该固定乘积。紧集上的 $f$ 一致有界，故第一层积分由假设对这些张量可测，再逐点收敛得到可测性，并由固定紧支集和有界性得到可积性。$R$ 为正测度，且在任一相对紧开矩形上被某常数倍 $\mu\otimes\mu'$ 支配。因此以 $\mu\otimes\mu'$ 为基底，有非负局部可积密度 $g$。

取 $T'$ 的一个可数紧穷竭，并对支集在每一穷竭层中的连续函数取一个可数一致稠密子集。用 $\varphi=h_1\otimes h_2$、$R=g(\mu\otimes\mu')$ 和 Tonelli，知对每个列入的 $h_2$，
\[
\int f(t,t')h_2(t')\,d\mu'(t')=\int g(t,t')h_2(t')\,d\mu'(t')
\]
在 $t$ 的局部零集之外成立。这是因为两边作为 $t$ 的局部可积函数，对任意 $h_1\in\mathcal K(T)$ 有同一积分。采用第二因子的可数紧穷竭，$g$ 的截面在同一个局部零集之外局部可积。去掉全部可数个例外，利用稠密性把等式扩展到每个 $h_2\in\mathcal K(T')$，得两个截面密度 $\mu'$ 几乎处处相等。记所去掉的局部 $\mu$ 零集为 $E$。由本节命题 4，$E\times T'$ 局部乘积零，在其上把 $g$ 改成 $f$ 后仍乘积可测。这给出题面要求的每个 $t$ 的结论，坏参数的截面无需单独可测。

**b)** 对几乎每个 $t$，截面在一个全测集连续，限制于该集合仍连续，因而截面可测。令 $h\in\mathcal K(T')$。取含其支集的紧集 $L$，以相容度量对 $L$ 作网径趋零的有限 Borel 分割。每个正 $\mu'$ 测度分片选一个 $t'_{nj}$ 使 $f(\cdot,t'_{nj})$ 可测，零测度分片可以忽略。对 几乎每个 $t$，在截面连续的 $t'$ 处，$f(t,t'_{nj})$ 沿含 $t'$ 的分片趋于 $f(t,t')$；对固定 $t$，函数值在 $L$ 上有界。故由主导收敛，
\[
\sum_j f(t,t'_{nj})\int_{B_{nj}}h\,d\mu'\ \longrightarrow\
\int f(t,t')h(t')\,d\mu'(t').
\]
左端均可测，得到 **a)** 的第二条件。

**c)** 固定 $t$，$t\prec t'$ 对余可数个 $t'$ 成立，所以该截面等于 1 几乎处处，乘任意 $h$ 后的积分是与 $t$ 无关的 $\int h\,d\mu'$。固定 $t'$，满足 $t\prec t'$ 的 $t$ 至多可数，故另一截面积分为 0。两条 **a)** 的假设都满足，且 $g$ 可取常值 1。

---
