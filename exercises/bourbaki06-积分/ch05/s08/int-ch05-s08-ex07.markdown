## 题面

**a)** 设 T, T′ 为两个局部紧空间；假设 T′ 具有可数基。设 μ 为 T 上的正测度，μ′ 为 T′ 上的正测度。设 f 为定义在 T × T′ 上的数值函数 ≥0，在 T × T′ 的每个紧子集上有界，且满足：$1^{\circ}$ 对几乎每个 $t \in \mathrm{T}$，函数 $t' \mapsto f(t, t')$ 是 $\mu'$ -可测的；$2^{\circ}$ 对每个函数 $h \in \mathcal{K}(\mathrm{T}')$，函数

$$
t \mapsto \int f (t, t ^ {\prime}) h (t ^ {\prime}) d \mu^ {\prime} (t ^ {\prime}),
$$

几乎处处有定义，是 $\mu$ -可测的。证明在这些条件下，存在一个函数 $g$（关于 $\mu \otimes \mu'$ 可测），使对每个 $t \in \mathrm{T}$，有 $f(t, t') = g(t, t')$，但一个 $\mu'$ -可忽略集 $\mathrm{A}_t$（依赖于 $t$）中的点除外。（证明：对每个函数 $\varphi \in \mathcal{K}(\mathrm{T} \times \mathrm{T}')$，函数 $t' \mapsto f(t, t')\varphi(t, t')$ 是 $\mu'$ -可积的（对几乎每个 $t \in \mathrm{T}$），且函数 $t \mapsto \int f(t, t')\varphi(t, t') d\mu'(t')$ 几乎处处有定义，是 $\mu$ -可积的；这里要用 Ch. III, §4, No. 1 的引理 1。其次注意，$\varphi \mapsto \int d\mu(t) \int f(t, t')\varphi(t, t') d\mu'(t')$ 是 $\mathrm{T} \times \mathrm{T}'$ 上以 $\mu \otimes \mu'$ 为基的正测度，应用 Lebesgue-Nikodym 定理；最后利用 $\mathcal{K}(\mathrm{T}')$ 中存在可数稠密集这一事实。）

**b)** 再设 T 可度量化。证明若满足：$1^{\circ}$ 对几乎每个 $t' \in T'$，函数 $t \mapsto f(t, t')$ 是 $\mu$ -可测的；$2^{\circ}$ 对几乎每个 $t \in T$，函数 $t' \mapsto f(t, t')$（关于 $\mu'$）几乎处处连续，则 a) 的条件成立。（利用 Ch. IV, §5 习题 13。）

**c)** 取 $\mathrm{T} = \mathrm{T}' = [0,1]$。承认连续统假设（S, Ch. III, §6, No. 4），设 $x \prec y$ 为 $\mathrm{T}$ 上的一个良序关系，它没有最大元，且对每个 $x \in \mathrm{T}$，使 $z \prec x$ 的 z 所成之集可数。若取 $\mu = \mu'$ 为 Lebesgue 测度，证明特征函数 $f$（即偶 $(t, t')$ 中使 $t \prec t'$ 的偶所成之集的特征函数）满足 $a$)，但 $\int f(t, t') d\mu(t) = 0$（对每个 $t' \in \mathrm{T}'$），而 $\int f(t, t') d\mu'(t') = 1$（对每个 $t \in \mathrm{T}$）。

## 解答

---
