## 题面

**第 10 题**

\* 本习题使用代数拓扑中的下列结果（Lefschetz 公式 $^{11}$）：设 X 是有限维紧流形，f 是从 X 到自身的一个态射。假设 X 中满足 $f(x) = x$ 的点 x 所成的集合 F 是有限的，并且对于所有 $x \in F$，数 $\delta(x) = \det(1 - \mathrm{T}_{x}(f))$ 都非零。如果 $\mathrm{H}^{i}(f)$ 表示由 f 诱导的向量空间 $\mathrm{H}^{i}(\mathrm{X}, \mathbf{R})$ 的自同态（对于 $i \geq 0$），则

$$
\sum_ {x \in \mathrm{F}} \delta (x) / | \delta (x) | = \sum_ {i \geq 0} (- 1) ^ {i} \operatorname{Tr} \mathrm{H} ^ {i} (f).
$$

设 G 是一个连通紧李群，T 是 G 的极大环面。对于 $g \in G$，记 $\tau(g)$ 为由 g 的左乘法在流形 G/T 上诱导的自同构。

**a)** 设 $t$ 是 $\mathrm{T}$ 中的一个元素，使得由 $t$ 生成的子群在 $\mathrm{T}$ 中稠密。证明 $\tau(t)$ 的不动点正是 $n\mathrm{T}$（其中 $n \in \mathrm{N}_{\mathrm{G}}(\mathrm{T})$）的类。从而 $(\mathrm{N}_{\mathrm{G}}(\mathrm{T}):\mathrm{T}) = \sum_{i}(-1)^{i}\dim_{\mathbf{R}}\mathrm{H}^{i}(\mathrm{G / T},\mathbf{R})$。

**b)** 令 g 是 G 的任意元素；证明 $\tau(g)$ 的不动点集非空，并由此给出定理 2 的另一证明。*

## 解答

a) \(gT\) 固定当且仅当 \(g^{-1}tg\in T\)。取幂再取闭包，得 \(g^{-1}Tg\subset T\)，同维即相等，故不动点恰为 \(N_G(T)/T\)，有限。在 \(nT\) 的切空间上，微分由 \(\operatorname{Ad}(n^{-1}tn)\) 作用于 \(\mathfrak g/\mathfrak t\)。\(n^{-1}tn\) 仍稠密生成 \(T\)，故此处没有特征值 \(1\)。该实正交算子的其它特征值成共轭对或为 \(-1\)，因此 \(\det(1-T\tau(t))>0\)。又 \(t\) 在连通群 \(G\) 中可连路径到 \(e\)，故 \(\tau(t)\) 同伦于恒等。Lefschetz 公式遂给 \(\chi(G/T)=|N_G(T)/T|\)。

b) 同样每个 \(\tau(g)\) 均同伦于恒等。若无不动点，题给 Lefschetz 公式以空不动点集适用，左边为零、右边为 a) 的正数，矛盾。一个不动点 \(xT\) 表明 \(x^{-1}gx\in T\)，即定理 2。

---
